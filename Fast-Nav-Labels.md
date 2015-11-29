Each Fast Nav level starts with a label.

The label names the object and tells how many records are in its associated drop down.

The label names are generated from the contents of the "label" field in "tbl_fast_nav".

The numeric counts can be generated because the queries that are the rowsources of the fast nav drop downs all start with the same field:"key". VBA extracts the name of the rowsource and then a decount() can be used count the records in that rowsource.

There are 2 functions that deal with labels:

**FN_get_label**(level_index As Integer) returns the label for a given level of the Fast Nav as a string

and

**FN_set_all_labels**(frm As Form) loops over all the levels in Fast Nav and sets the label (and count) for each of them.