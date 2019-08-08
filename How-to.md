Find methods to all your answers here.
* [PDM](#PDM)
* [Modeling](#Modeling)
  * [Add configuration/design table](#Add-configurationdesign-table)
  * [Update configuration/design table](#Update-configurationdesign-table)
  * Use a macro
  * Add a part reference
  * 
* [Excel](#Excel)
* [Macros](#Macros)

# PDM
# Modeling
## Add configuration/design table
New parts created from AvaSure templates should already have a design table inserted. For updating the table see [Update design table](#Update-configurationdesign-table).

The easiest way to add a design table is to use the macro found at `C:\AvaSure\Data\Macros\design_table.swp`. To manually add a table:
 * Click "Insert" > "Tables" > "Design Table...".
 * Choose "From file".
 * Browse to and select "C:\AvaSure\Data\Tables\design.xlsx".
 * Uncheck "Link to file".
 * Choose "Allow model edits to update the design table".
 * Check ONLY "New Configurations".
 * Click green check.
 * A table will pop up. Click off the table or green check to return to the model.
 * Click "OK" to the error message.
## Update configuration/design table
 * In the configuration tab, expand "Tables".
 * Right click on "Design Table" > "Edit Table".
 * In window that pops up, select all configurations (Ctrl+click or Shift+click).
> If you miss this step or do not select all configurations you must delete the table and start from the beginning.
 * Click "OK".
 * Resize the window so only the configuration data is showing. No empty rows or columns shown, this will drive the drawing.
 * Auto-resize the columns.
> Double click the line at the top between each column to do this.
 * Click the green check.
## Use a macro
## Add a part reference
# Excel
# Macros