Pauses the command prompt for certain amount of time.

# Help
<pre>
TIMEOUT [/T] timeout [/NOBREAK]

Description:
    This utility accepts a timeout parameter to wait for the specified
    time period (in seconds) or until any key is pressed. It also
    accepts a parameter to ignore the key press.

Parameter List:<br>
    /T        timeout       Specifies the number of seconds to wait.
                            Valid range is -1 to 3600 seconds.
    /NOBREAK                Ignore key presses and wait specified time.

NOTE: A timeout value of -1 means to wait indefinitely for a key press.
/NOBREAK can't be the only parameter.
</pre>