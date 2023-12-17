Pauses the command prompt for certain amount of time.

# Help
TIMEOUT [/T] timeout [/NOBREAK]

Description:<br>
    This utility accepts a timeout parameter to wait for the specified<br>
    time period (in seconds) or until any key is pressed. It also<br>
    accepts a parameter to ignore the key press.

Parameter List:<br>
    /T        timeout       Specifies the number of seconds to wait.<br>
                            Valid range is -1 to 3600 seconds.<br>
    /NOBREAK                Ignore key presses and wait specified time.

NOTE: A timeout value of -1 means to wait indefinitely for a key press.<br>
/NOBREAK can't be the only parameter.