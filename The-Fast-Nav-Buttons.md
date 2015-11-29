Fast Nav is made up of one or more levels
each level has a drop down control and a row of buttons
each button has its own logic.

**"Go"**: the go button displays a record in the right side of the form. It is only enabled when a record has been selected in the associated drop down
It also displays (if one exists) a subform at the bottom of the left hand menu that contains the "command" buttons for the record being displayed: for example a button named "Delete". These subforms are specific to their level and can have buttons added to them and programmed to take actions independently of the Fast Nav framework

**"Search"**: The search button is always enabled, since a search by form is always possible. The search button displays a form to the right that allows a "query by form". It should contain a list of fields the user can search by and a button that runs the search using all the fields the user typed something into as criteria. It should display the selected records with a "go" button on each record. When the "go" button is click for a record the drop down box for that level should be set to that record, and the full record should be displayed to the right.

**"New"**: the new button is enabled on all levels. It always opens a popup form that contains all the required fields for the new record. If the new record requires foreign key values and those have already been set in higher levels of Fast Nav, then the fields will automatically be filled in on the "new" forms. If not, the user will need to select them in order to create the record. 

One reason for interposing a popup for all new records is to deal with the problem of "required" fields. The popup form should contain all the "required" fields for the record it is creating and not create the new record if they are not filled in. This means that the full record always has the required fields filled in and does not required complicated logic to make sure the user does not leave them empty. 

**"Print"**: the print button is enabled only when its level has a record selected in the drop down. This implies that all record types will have a default hard copy report that they can "print". If other reports can be printed for a given record type, the print buttons for those reports should be placed on the "buttons" subform for that record type.

**"Clear"**: the clear button is enabled only when its level has a record selected. When clicked it will clear that level and then clear any dependent levels as well. This will reset the right had subform to the opening subform which displays no record.