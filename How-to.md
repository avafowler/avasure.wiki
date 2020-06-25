Find methods to all your answers here.
* [PDM](#PDM)
  * [Production release process](#Production-release-process)
  * [Export BOM](#Export-BOM)
* [Modeling](#Modeling)
  * [Add configuration/design table](#Add-configurationdesign-table)
  * [Update configuration/design table](#Update-configurationdesign-table)
  * [Use a macro](#Use-a-macro)
  * [Add a part reference](#Add-a-part-reference)
* [Drawing](#Drawing)
  * [Insert a revision table](#Insert-a-revision-table)
  * [Insert a design table](#Insert-a-design-table)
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
 * Using Windows Explorer, navigate to PDM vault directory containing assembly.
 * Select assembly.
 * Click on the `Bill of Materials` tab.
 * Select the relevant assembly version.
> Typically you should only selected released versions, these will have a red check next to them (e.g. 3.0, 2.5, 0.2).  
>
> Versions that have a description starting with the word `HOTFIX` should be identical to the most recent released version and should be used.
 * Select the configuration you are interested in.
 * Click the `Save` icon ➡ `Save as...`.
 * Change `Save as type` to `CSV`.
 * Save to a directory, preferably outside the PDM vault.
 * Click `Yes` when asked `Would you like to create a Level column in the CSV file?`
 * Right click on the CSV file and edit with Notepad++ or another text editor that has regex pattern replacement.
 * In Notepad++, press `Ctrl+H`.
 * `Find what` ➡ `[^,"]\K(")(?!".*",)(?=.*",)`.
> Make sure you do not select the period at the end of the above line.
 * `Replace with` ➡ `""`.
 * `Search Mode` ➡ `Regular expression`.
 * Click `Replace All`.
 * Save and close CSV file.
 * In Excel, press `Ctrl+O`.
 * Change the file type to `All Files` or `Text Files` and select your CSV file.
 * `Original data type` ➡ `Delimited`.
 * Check `My data has headers.`
 * `Next`.
 * For the `Delimiters` options, only check `Comma`.
 * `Next`.
 * Set the `Column data format` for the `Level` and `Revision` columns to `Text`.
 * `Finish`.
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
# Drawing
## Insert a revision table
 * In top toolbar click `Insert` ➡ `Tables` ➡ `General Table...`.
 * Click the table template browse button, it looks like a star.
 * Use the file `C:\AvaSure\Data\Tables\revisions.sldtbt`.
 * Check `Attach to anchor point`.
 * Set the inner and outer border to `0.0071in`.
 * Check `All uppercase`.
 * Click the green `OK` check mark.
> The revision table is updated automatically by the PDM system. Do not make any manual edits to it. If it has been edited, delete it and reinsert the table.
## Insert a design table
 * Right click a main view in the drawing ➡ `Tables` ➡ `Design Table...`.
> Choose a view that will not be deleted. If the view is removed the design table will stop updating.
 * Click and drag the table to the upper left corner of the drawing.
> You can also use the macro found here `C:\AvaSure\Data\Macros\move_design_table.swp`. Select the design table then run the macro for exact placement.
# Excel
# Macros