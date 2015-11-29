The Fast Nav menu can be made up of an arbitary number of levels. 4 are on the main form in the demo, with 6 more in the hidden footer that can be cut and pasted into the main form if they are needed.

Each level is made up of a label, a drop down control, and 5 buttons. Each of these is named with the number of the level as the last part of its name:label_1, cbo_1, cmd_go_1, cmd_search_1, cmd_new_1, cmd_clear_1, for example.

The code that has to be re-written for each different implementation of Fast Nav is in the fast_nav_custom_code module.

The code in the fast_nav module is independent of the current number of levels being used.

