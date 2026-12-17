# QTO Steel Report — Trimble Connect extension

A Trimble Connect 3D-viewer extension that reads the selected steel objects and
produces:

- a **size-bracket table** (XS / S / M / L / XL / XXL by kg/m) per material, and
- a **Material Takeoff** (by material + profile),

and exports the bracket table as a PDF.

All weights are **Tekla gross weights (`WEIGHT_GROSS`)**, i.e. the weight
*before* cuts, fittings and holes, in tonnes.

---

## Why you need an extra step in Tekla

Tekla has three different weight attributes:

| Tekla attribute | Meaning |
|---|---|
| `WEIGHT`        | Default part weight (what most reports show) |
| `WEIGHT_NET`    | Weight after cuts / fittings / holes |
| `WEIGHT_GROSS`  | Weight before cuts / fittings (the full stock bar or plate) |

When you export a model to IFC for Trimble Connect, Tekla's default property sets
only include the normal **Weight**. **`WEIGHT_GROSS` is not exported unless you add it
yourself.** If it is missing, the extension leaves those objects out of the
report and shows a warning, so the totals are never silently wrong.

## How to add `WEIGHT_GROSS` to the export (once)

Menu names change a little between Tekla versions, but the steps are the same.

1. In Tekla open **File → Export → IFC**.
2. Next to **Additional property sets**, click **Edit…**.
3. In the property set definition dialog:
   1. Click **New** and give the definition a name, e.g. `QTO_Gross`.
   2. Add a **property set**, e.g. `QTO`.
   3. Under the entity types it applies to, tick at least **Beam, Column, Member,
      Plate** (all the steel part types you want in the report).
   4. Add a **property** with:
      - **Name:** `WEIGHT_GROSS` (use exactly this name)
      - **Type / source:** Template attribute
      - **Attribute:** `WEIGHT_GROSS`
      - **Data type:** Float / Double
      - **Unit:** kg
   5. *(Optional, makes the kg/m bracket more accurate)* add `LENGTH_GROSS`
      (template attribute `LENGTH_GROSS`, unit mm) the same way.
   6. **Save.** Tekla stores this as an XML file in the model's
      `AdditionalPSets` folder. Copy that file into your company or project
      folder if you want it in every model.
4. Back in the IFC export dialog, pick `QTO_Gross` under
   **Additional property sets**, save the export settings, and export.
5. Upload the new IFC to Trimble Connect **as a new version of the same file**.

**Alternative:** on the IFC export's **Advanced** tab, tick **Base quantities**.
Tekla then exports `Qto_*BaseQuantities` with a `GrossWeight` value, which the
extension also accepts. The custom `WEIGHT_GROSS` property above is preferred
because it is exactly the same value Tekla shows for `WEIGHT_GROSS`.

## Check that it worked

1. Open the model in Trimble Connect and start the extension.
2. Select one steel part and click **Inspect Weight Properties**.
3. You should see `✔ Gross weight found: WEIGHT_GROSS = …`, plus a list of every
   weight / length property on that part and the property set it came from.

After **Show Values** / **Generate Report**, the line *“Weight read from: …”* shows
which property was used and how many objects used it.

## Property names the extension accepts as gross weight

In priority order (not case-sensitive): `WEIGHT_GROSS`, `tk_WEIGHT_GROSS`, `GROSS_WEIGHT`,
`Gross weight`, `Weight gross`, `GrossWeight` (IFC base quantities).

Values can be plain numbers (read as kg) or text such as `123.4 kg` / `0.12 t`.

## Fallback option

The checkbox **“If gross weight is missing, use WEIGHT instead”** is off by
default. Turn it on only for a quick estimate on an old export. The report then
warns how many objects used `WEIGHT` instead of gross weight.

## Filter rule

An object is counted only if `MATERIAL_TYPE == STEEL` and `CLASS_ATTR` is in
500–599 or 1100–1199 (same rule as the reference Tekla `.rpt`).
