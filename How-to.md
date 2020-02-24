Find methods to all your answers here.
* [PDM](#PDM)
  * [Production release process](#Production-release-process)
  * [Export BOM](#Export-BOM)
* [Modeling](#Modeling)
  * [Add configuration/design table](#Add-configurationdesign-table)
  * [Update configuration/design table](#Update-configurationdesign-table)
  * [Use a macro](#Use-a-macro)
  * [Add a part reference](#Add-a-part-reference)
* [Excel](#Excel)
* [Macros](#Macros)

# PDM
## Production release process
Any edits other than the below instructions are forbidden during a major revision. Major revisions must match the most recent minor revision in all aspects except for the revision numbers.
 * Request major revision for both model and drawing.
 * Check out both model and drawing.
 * Open model.
> For models that use both a part and assembly, like some sheet metal parts, go through approval for the part first then the assembly. This leaves the assembly referencing the latest version of the part.
 * Edit design table and change all revisions to next major revision.
 * Save and check in model.
> Comment note should look like "UPDATED DESIGN TABLE REVISIONS".
 * Approve model major revision.
> Comment note **must** be "PRODUCTION RELEASE".
 * For each model configuration, save a neutral file `<part number>_R<revision number>.STEP`.
 * Open drawing and allow design table to update.
 * Save drawing to update references then check in.
> Comment note should look like "UPDATED REFERENCES".
 * Approve drawing major revision.
> Comment note **must** be "PRODUCTION RELEASE".
 * Save drawing as `<series number>.PDF`.
 * If part is sheet metal, also save drawing as `<series number>.DXF`.
 * Upload any neutral file types to Dropbox and notify internal and external vendors.
## Export BOM
 * 
# Modeling
## Add configuration/design table
The easiest way to add a design table is to use the macro found at `C:\AvaSure\Data\Macros\design_table.swp`. To manually add a table:
 * Click `Insert` > `Tables` > `Design Table...`.
 * Choose `From file`.
 * Browse to and select `C:\AvaSure\Data\Tables\design.xlsx`.
 * Uncheck `Link to file`.
 * Choose `Allow model edits to update the design table`.
 * Check ONLY `New Configurations`.
 * Click green check.
 * A table will pop up. Click off the table or green check to return to the model.
 * Click `OK` to the error message.
## Update configuration/design table
 * In the configuration tab, expand `Tables`.
 * Right click on `Design Table` > `Edit Table`.
 * In window that pops up, select all configurations (Ctrl+click or Shift+click).
> If you miss this step or do not select all configurations you must delete the table and [re-add the design table](#Add-configurationdesign-table).
 * Click `OK`.
 * Resize the window so only the configuration data is showing. No empty rows or columns shown, this will drive the drawing.
 * Auto-resize the columns.
> Double click the line at the top between each column to do this.
 * Click the green check.
## Use a macro
## Add a part reference
# Excel
# Macros