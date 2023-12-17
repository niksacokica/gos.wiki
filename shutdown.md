Turns off the gOS.

# Help
Usage: shutdown [/r | /a | /s] [/t xxxx]

    No args    Turn off the gOS with no time-out or restart.<br>
    /r         Shutdown and restart the gOS after 1 second.<br>
    /a         Abort a system shutdown.<br>
               This can only be used during the time-out period.<br>
    /s         Marks the gOS for shutdown. Must be used when using /t.<br>
               Otherwise does the same thing as no arguments.<br>
    /t xxxx    Set the time-out period before shutdown to xxxx seconds.<br>
               More than one use will overwrite prevoius timers.<br>
               The valid range is 0-3600 (1 hour).<br>
               Must be used with either /r or /s.