The Fast Nav menu can be made up of an arbitary number of levels. 4 are on the main form in the demo, with 6 more in the hidden footer that can be cut and pasted into the main form if they are needed.

Each level is made up of a label, a drop down control, and 5 buttons. Each of these is named with the number of the level as the last part of its name:label_1, cbo_1, cmd_go_1, cmd_search_1, cmd_new_1, cmd_clear_1, for example.

The code that has to be re-written for each different implementation of Fast Nav is in the fast_nav_custom_code module. Here you will find the code that deals with any dependencies between the levels. If the records shown in the drop down for one level should change depending on what is selected on one or more higher levels, this is where to write that code. If lower levels should be nulled out when a higher level is selected, that code also goes in these functions.

The default behavior is that, in the beginning, all the levels have records in their drop downs. As soon as a level has a specific record selected then the other level drop downs reflect that choice. For example, in the beginning all orders can be selected. Once a customer is selected then only the orders for that customer appear in the orders drop down.

The code in the fast_nav module is independent of the current number of levels being used.

