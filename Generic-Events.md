Fast Nav uses Generic Events.

For example, the On Open event in the property sheet for the Fast Nav form has the code: =on_open([Form]). The idea behind generic events is that all forms that want to run code when they open calls this same event, passing themselves as a form object parameter.

The generic event functions are in the "events" module.

In this case on_open looks like this:

    >Public Function on_open(frm As Form)
    >' this function should be written into the event property of any form that wants to call on open events              
    >' first run the functions that should be run when ALL forms open
    >5   If get_config(config_name:="use yellow") Then
    >10        Call helper_make_controls_without_data_yellow(frm:=frm)
    >20  End If
    >    ' then check to see if this form has an on open event to run
    >40  If event_is_event_registered(form_name:=frm.Name, event_name:="Form_Open") Then
    >        'if it does then run the function assigned to the event, passing along the form object
    >        Dim sub_name As String
    >30      sub_name = frm.Name & "_Open"
    >50      Call Application.Run(sub_name, frm)
    >60    End If
    >End Function

An event registry table is maintained so that every event property on every form and control does not have to call its generic event.