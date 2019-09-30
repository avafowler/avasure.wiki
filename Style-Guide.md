The purpose of this guide is to set standards for best practices of document creation so that there is uniformity between files. There are several advantages of this:
1. Produce higher quality and consistent data for both internal and external customers.
1. Speed up on-boarding for new hires.
1. Reduce time it takes to start working on documents created by someone else.
1. Create uniform documents so that automated tasks can be executed against them.

The first step to keeping documents consistent is to use AvaSure templates. Make sure you are using the correct template **before** you create a new document.

* [Drawings](#drawings)
  * [Layout](#layout)
  * [Views](#views)
    * [Section](#section)
	* [Auxiliary](#auxiliary)
	* [Detail](#detail)
  * [Dimensioning](#dimensioning)
  * [Datums](#datums)
  * [Profile](#profile)
  * [Tolerances](#tolerances)
  * [Notes](#notes)
  * [Balloons](#balloons)
* [Parts](#Parts)
  * [Modeling](#Modeling)
  * [Configurations](#Configurations)
    * [Typical Configurations](#Typical-configurations)
    * [Configuration Settings](#Configuration-Settings)
    * [Typical Display States](#Typical-display-states)
  * [File Card](#File-Card)
* [Assemblies](#assemblies)

# Drawings
The purpose of AvaSure drawings is **not** to create a document that can recreate a part. The purpose is to act as a contract with a supplier. Suppliers manufacture a part based on model data. The drawing is the inspection document used to determine if the part is acceptable or not. AvaSure drawings are more contracts than blueprints.

[ASME Y14.5-2009](https://www.asme.org/products/codes-standards/y145-2009-dimensioning-and-tolerancing) is the overarching guideline for AvaSure drafting standards and practices.

Primary units are inch, pounds, and seconds. Default number of digits are below:

|Unit       |Digits |
|-----------|-------|
|Inch       |.123   |
|Millimeter |.1     |
|Pound      |.12    |
|Degree     |.1     |

Default font is 8pt Century Gothic.

Unless there is a specific need to use a different size, use drawing size B.

## Layout
Orient main views to match orientation in top level assembly.

There is no need to fit everything on one page so give the drawing room and do not clutter the first page with dimensioning details for multi-page drawings. Typical layout is as follows:

* Sheet 1 (Main)
  * Front view
  * Side view
  * Top view
  * Trimetric view
  * Revision table (upper-right corner)
  * Design/configuration table (upper-left corner)
  * Notes (lower-left corner)
  * Bill of material (assemblies only, upper-left corner)
  * Overall reference dimensions
* Sheet 2+ (Details)
  * Section views
  * Auxiliary views
  * Detail views
  * Dimensional and profile tolerancing
* Last Sheet (Finish)
  * Surface finish trimetric view
  * Surface quality trimetric view
  * Tool surfaces trimetric view

![alt text](https://github.com/avafowler/avasure/raw/master/images/drawing%20layout.png "Typical drawing layout")
> Example of the first sheet of a typical drawing layout.

## Views
Avoid setting view scales individually. Preferred scale settings in order: `Use parent scale` > `Use sheet scale` > `Use custom scale`. If view scale differs from the sheet scale, include view scale in view label.

If view is rotated, include a rotation angle and direction in view label.

Display style as `Hidden Lines Removed` and `High Quality`.

Unless there is a reason otherwise, use the finish configuration of a part for drawing views.

Use the Hardware Hidden display state for sheet metal with fastener hardware. Sheet metal trimetric views use the default display state to call out hardware.

Any non-standard view must have a view label.

### Section
Use the `Slice section` view option for sections that will have profile callouts.

Do not use the `Emphasize outline` view option.

The `Partial section` view option can be useful in specific situations. Only use if needed.

The section line type is a dashed line style at 0.0098" thickness.

### Auxiliary
Views can be rotated by right clicking > `Align Drawing View` > `Horizontal to Sheet (Counter)Clockwise`.

The auxiliary line type is a chain line style at 0.0098" thickness.

### Detail
Detail views are rectangular with the `With Leader` and `Profile` style.

The `Jagged outline` option should be turned on with the `Shape Intensity` set to whatever looks the best.

The detail line type is a solid line style at 0.0071" thickness.

## Dimensioning
For a basic rundown of GD&T symbols, refer to the [GD&T Basics website](https://www.gdandtbasics.com/gdt-symbols/) or download and take a look at this [cheat sheet](https://github.com/avafowler/avasure/blob/master/pdfs/GD%26T%20Wall%20Chart.pdf).

General areas that require dimensioning are:
* Interface areas
* Clearance areas
* Visually important surfaces

> The three situations above are **very** important. It is critical that you consider how a part fits into the larger assembly. This drives the entire dimension scheme.

For simple parts, it may be sufficient to use linear or ordinate dimensions with a tolerance. The most common tolerances to use are either basic, symmetric, or limit. A basic tolerance references the symmetric tolerance specified in the title block.

![alt text](https://github.com/avafowler/avasure/raw/master/images/linear%20-%20basic.png "Linear basic dimension")
![alt text](https://github.com/avafowler/avasure/raw/master/images/ordinate%20-%20basic.png "Ordinate basic dimension")
> Basic tolerance

![alt text](https://github.com/avafowler/avasure/raw/master/images/linear%20-%20symmetric.png "Linear symmetric dimension")
![alt text](https://github.com/avafowler/avasure/raw/master/images/ordinate%20-%20symmetric.png "Ordinate symmetric dimension")
> Symmetric tolerance

![alt text](https://github.com/avafowler/avasure/raw/master/images/linear%20-%20limit.png "Linear limit dimension")
![alt text](https://github.com/avafowler/avasure/raw/master/images/ordinate%20-%20limit.png "Ordinate limit dimension")
> Limit tolerance

Additionally, reference dimensions are used for convenience and are informational only. They should never be used to govern production product geometry. They are denoted by `()`. Do not manually edit the dimension to have parentheses, use the Solidworks reference toggle after selecting the dimension. Reference dimensions are used for:
* Overall dimensions.
* Flange lengths.
* Non-orthogonal angles.
* Any additional dimension required for manufacturing.

Do not dimension to centerlines or construction sketches.

Avoid dimensioning in views not normal to the feature dimensioned.

For more complex parts it is recommended to use GD&T datums and profile callouts.

## Datums
Datums must be either a planar or circular surface or, if needed, a point in the model. Curved surfaces and edges cannot be used.

Datums should be arranged so that they constrain all 6 degrees of movement. This usually requires three separate datums.

In general, try to order datums by importance starting from `A`. Determine importance by how a part fits into an assembly. Planes and axes that interact with other parts are typically good candidates for a datum. Also consider how the placement would work out in the real world. When a part is being measured, will it be able to sit in a fixture of these datums?

## Profile
Profile callouts are the preferred GD&T element in drawings.

Ideally, profiles are called out in a section views. Less preferable would be a view normal to the profile. Avoid profile callouts on surfaces not normal to the view if possible.

Remember that a tolerance of ±0.010" would be represented by 0.020" in the reference frame.

## Tolerances
All non-reference dimensions require a tolerance.

Here are some tolerances to start off with. Make sure to check what the supplier's capabilities are before kicking off tooling.

|Process                |Base Tolerance |Additional Tolerance/Inch |
|-----------------------|---------------|--------------------------|
|Die Cast (Standard)    |±0.010"        |±0.001"                   |
|Die Cast (Precision)   |±0.002"        |±0.001"                   |
|Injection Molded       |±0.006"        |±0.002"                   |
|Thermoformed           |±0.015"        |±0.001"                   |
|Thermoformed (Trimmed) |±0.015"        |±0.000"                   |
|Thermoformed (Holes)   |±0.005"        |±0.000"                   |
|Machined/CNC           |±0.005"        |±0.000"                   |
|Sheet Metal Formed     |±0.020"        |±0.000"                   |
|Sheet Metal Blanked    |±0.005"        |±0.000"                   |

Check the [PDFs](https://github.com/avafowler/avasure/tree/master/pdfs) directory for additional design guides.

## Notes
All drawing notes belong in the note block on sheet one. If a note needs a leader to indicate an area, use a numbered square balloon corresponding to that note number.

Note section headers are unnumbered and underlined. Add blank line space between sections.
* `Paragraph spacing` 0.1"

Notes are number listed starting at 1. New sections do not restart numbering.
* `Line spacing` 0.05"
* `Indent` 5
* `Indent increment` 0

Numbering format is with periods. Do not show periods with borders.

Notes that have a callout balloon in the drawing should have a square border size 0.167in.

Try to keep notes to a single column. If the sheet layout requires it, a second column can be used however this is not preferred.

## Balloons
For note callouts use a square balloon sized .167" with a bent leader. In sheet metal drawings, the appropriate view for hardware (PEM, etc.) callouts is the isometric or trimetric view. This is typically the only view with the hardware visible and able to be seen in the correct orientation. Normal views show the hardware in ambiguous positions.

For item number callouts use a circular balloon sized .167" with a straight leader.

In assemblies with a bill of material table, try using `Auto Balloon` or `Magnetic Line` to space the balloons evenly.

# Parts
## Modeling
**This section needs editing**
 * Model parts and assemblies oriented how they will be in the final assembly.
 * Fully define all mates, use locked rotation when needed.
 * Fully define all sketches.
 * Remove unused features.
 * No fixed parts/assemblies.
 * Part names simply part number only (A-xxxxxx).
 * Part descriptions use spaces, not underscores.
 * Minimize features without constraining design. More features is more SW rebuild time.
 * Model features in order of base geometry.
 * Model the smallest amount of symmetry possible, mirror and pattern the body once you have modeled the section.
 * Use the hole feature for hole groups that use the same fastener/pem/component. Use pattern driven component pattern in the assembly to match components to pattern.
 * Complicated features to bottom of featuremanager?
 * Name important/critical features and sketches.
 * Model about origin.
 * Use symmetry lines and symmetry features in sketches when possible.
 * Fasteners get mate references.
 * Cosmetic fillets and chamfers are the last features added.
 * Use fillet features, not sketched fillets.
 * Use logical sketch relations over dimensions when possible.
 * Relations > dimensions in sketches.
 * Use fillet feature, don't put fillets in sketches.
 * Use pattern feature, don't put patterns in sketches.
 * Avoid giving a sketch multiple children, do one sketch per feature.
 * Finish part with one body. Delete any extra working solids or surfaces.
 * If you import part into part, add a delete body feature to only keep important bodies.
 * Consider if you need keep body or delete body.
 * 1 Part = 1 body.
 * Don't locate body for imported part unless necessary. Origins match up by default. Use body move feature otherwise.
## Configurations
### Typical Configurations
Use this table to determine as a starting point for what configurations you may need for a part.

| Part Type | Form | Blank | Cast | Mold | Cut | Extrude | Print | Machine | Fabricate | Weld | Finish | --- |
| --- |:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Purchased |  |  |  |  |  |  |  |  |  |  |  | ✔ |
| Thermoformed | ✔ |  |  |  |  |  |  | ✔ |  |  | ✔ |  |
| Sheet Metal |  | ✔<sup>†</sup> |  |  |  |  |  |  | ✔ |  | ✔ |  |
| Die Cast |  |  | ✔ |  |  |  |  | ✔ |  |  | ✔ |  |
| Plastic Molded |  |  |  | ✔ |  |  |  | ✔ |  |  | ✔ |  |
| Die Cut |  | ✔ |  |  | ✔ |  |  |  |  |  | ✔ |  |
| Extruded |  |  |  |  |  | ✔ |  | ✔ |  |  | ✔ |  |
| Weldment |  |  |  |  |  |  |  |  | ✔ | ✔ | ✔ |  |
| Machined/CNC |  |  |  |  |  |  |  | ✔ |  |  | ✔ |  |
| Printed |  |  |  |  |  |  | ✔ |  |  |  | ✔ |  |

<sup>†</sup>Hardware should be suppressed in this configuration (e.g. PEM standoffs, rivet nuts, etc.).
### Configuration Settings
Each configuration should have the following settings:

| Setting | Option |
| --- | --- |
| `Configuration name` | `A-XXXXYY` or `---` |
| `Description` | Same as `Configuration name` |
| `Use in bill of materials` | Unchecked |
| `Bill of Materials Options` | `Configuration Name` |

The `Configuration name` is the part number if that is available. All configurations within a part should start with the same characters, e.g. `A-1234`. The series number is this plus `00`, e.g. `A-123400`. The last two numerals will denote the part number starting with `01` and go up from there, e.g. `A-123404`, `A-123409`, `A-123412`.
### Typical Display States
For a given configuration type, these are the corresponding display states to add.

| Display State | Form | Blank | Cast | Mold | Cut | Extrude | Print | Machine | Fabricate | Weld | Finish | --- |
| --- |:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Surface Quality | ✔ |  | ✔ | ✔ |  | ✔ | ✔ | ✔ |  |  | ✔ |  |
| Tool Surface | ✔ |  | ✔ | ✔ |  |  |  |  |  |  |  |  |
| Surface Finish |  |  |  |  |  |  |  |  |  |  | ✔ |  |
| Hardware Hidden |  |  |  |  |  |  |  |  | ✔ | ✔ | ✔ |  |
## File Card
| Setting | Option |
| --- | --- |
| `Part Number` | Part number or `---` |
| `Revision` | Use part revision or for hardware use `-`. |
| `Description` | Use all capital characters |
| `Material` | Driven by part material in Feature Tree |
| `Weight` | Automatically calculated when material is set |
| `Created By` | `First initial`. `Last name` |
| `Date` | YYYY-MM-DD |
| `Project Name` | Use all capital characters. Optional |
| `Project Number` | Use all capital characters. Optional |
| `Vendor Name` | Use all capital characters. Optional |
| `Vendor Number` | Use all capital characters. Optional |
# Assemblies