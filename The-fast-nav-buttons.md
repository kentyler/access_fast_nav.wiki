Fast Nav is made up of one or more levels
each level has a drop down control and a row of buttons
each button has its own logic.

**"Go"**: the go button displays a record in the right side of the form. It is only enabled when a record has been selected in the associated drop down
It also displays (if one exists) a subform at the bottom of the left hand menu that contains the "command" buttons for the record being displayed: for example a button named "Delete". These subforms are specific to their level and can have buttons added to them and programmed to take actions independently of the Fast Nav framework

**"Search"**: The search button is always enabled, since a search by form is always possible. The search button displays a form to the right that allows a "query by form". It should contain a list of fields the user can search by and a button that runs the search using all the fields the user typed something into as criteria. It should display the selected records with a "go" button on each record. When the "go" button is click for a record the drop down box for that level should be set to that record, and the full record should be displayed to the right.
