Starts a new instance of the command prompt.

# Help
CMD [/Q] [/T:{<f><b> | <f>}] [[/C | /K] string]

No args                Starts the new command prompt
<br>/Q                     Turns echo off
<br>/T:{\<f>\<b> | \<f>}      Sets the foreground/background colors (see HELP COLOR for more info)
<br>/C                     Carries out the command specified by string and then terminates
<br>/K                     Carries out the command specified by string but remains

Note that multiple commands separated by the '&&' are accepted for string.

If /C or /K is specified, then they must be at the end.