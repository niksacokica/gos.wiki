Starts a new instance of the command prompt.

# Help
<pre>
CMD [/Q] [/T:{&lt;f>&lt;b> | &lt;f>}] [[/C | /K] string]

No args                Starts the new command prompt
/Q                     Turns echo off
/T:{&lt;f>&lt;b> | &lt;f>}      Sets the foreground/background colors (see HELP COLOR for more info)
/C                     Carries out the command specified by string and then terminates
/K                     Carries out the command specified by string but remains

Note that multiple commands separated by the '&&' are accepted for string.

If /C or /K is specified, then they must be at the end.
</pre>