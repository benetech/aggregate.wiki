Subform:

1. Add "sub_" to version name in settings e.g. "sub_20160909".
2. Add "instance_name" to settings with value "name".
3. Add "model" worksheet with "name" and "type" columns.
4. Define name for unique id that will connect subform with for form(e.g. "field_id") and put it there. 
5. Add initial worksheet from example below. 


Original form:

1. Define text field in survey with the name of id from subform.
2. Add new query to queries worksheet and use it in survey:

-query_type: linked_table

-linked_form_id: name of the form to edit

-linked_table_id: name of the data table that form should effect

-selection: put here id that was defined before + " = ?" e.g. "id = ?"

-selectionArgs: [ data('id') ]

-auxillaryHash: 'id='+opendatakit.encodeURIDataElement('id')

Note: 'id' is id that was defined before.


Example original form link:
https://docs.google.com/spreadsheets/d/1ZP_Uq8j6uXtk5E9so84fCe2ujkw41rBqIM2sqlKwMHM/edit?usp=sharing

Example subform link:
https://docs.google.com/spreadsheets/d/1nThn9g9SAWD-SlpfpGiLgMMeUBuqWYZ8IpcaCAVTiH0/edit?usp=sharing
