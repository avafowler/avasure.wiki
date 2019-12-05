Checklists to help you submit approval ready documents.
* [Documents](#Documents)
  * [Drawings](#Drawings)
  * [Parts](#Parts)
    * [Screws](#Screws)
    * [PEM hardware](#PEM-hardware)
    * [General hardware](#General-hardware)
    * [Common components](#Common-components)
  * [Assemblies](#Assemblies)
* [Process](#Process)
  * [State change](#State-change)
  * [blank](#blank)
# Documents
## Drawings
- [ ] Sheet format is latest
- [ ] Note location
- [ ] Note formatting
- [ ] Design table location
- [ ] Document properties
- [ ] Section/aux/detail line type and thickness
- [ ] Section views
	- [ ] Emphasize outline off
	- [ ] Hatch pattern scaling to finest option
- [ ] Revision table description makes sense
- [ ] Each sheet zoomed to fit
- [ ] Surfacing tables correctly copied from excel
- [ ] Display states not missing colors
- [ ] Dangling dimensions/virtual sharps/notes
- [ ] Views either have their scale noted or match the sheet scale
- [ ] Dimensions are not auto squished together
- [ ] Required notes are all there
	- [ ] Check specifically for surface callout, reference dimension, and key characteristic notes
- [ ] For drawings, revision has not been manually changed
- [ ] Typos
- [ ] Tolerance precision (number of digits)
- [ ] Use builtin tools for dim tolerance, don't manually fudge
- [ ] View labels and notes use default text format
- [ ] Notes use builtin numbering, not manual
- [ ] ECO property filled out if applicable
- [ ] Don't use drawing sketch points to make dimensions
- [ ] Dimensions do not have a manual `2X` or similar. Only time that is used is when feature patterns automatically create it
## Parts
- [ ] File card filled out
- [ ] Configurations added for each process
- [ ] Display states added and correct
- [ ] Design table updated
- [ ] Material specified
- [ ] Material and thickness linked for each configuration
- [ ] Sketches and reference geometry hidden
- [ ] Doing a full rebuild does not break model (ctrl+q)
- [ ] Only have inserted parts that are needed, all unneeded inserted parts are removed
- [ ] Inserted parts have a corresponding Body Move feature
- [ ] Vestigial features are deleted
- [ ] All referenced parts are checked in (inserted parts, decals, etc.)
### Screws
- [ ] Run lighting macro
- [ ] Run update document properties macro
- [ ] Run set tessellation quality macro
- [ ] Run screw check macro
- [ ] Resolve issues that the macros identified
### PEM hardware
### General hardware
### Common components
## Assemblies
- [ ] File card filled out
- [ ] Design table updated
- [ ] Configurations added. Matched up to part configurations if needed
- [ ] Display states added and correct
- [ ] Properties connected back to part (material)
- [ ] Thickness manually added for sheet metal pem assemblies
- [ ] Sketches and reference geometry hidden
- [ ] Parts are fully defined but not fixed
- [ ] Doing a full rebuild does not break model (ctrl+q)
# Process
## State change