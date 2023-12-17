Turns off the gOS.

# Help
<pre>
Usage: shutdown [/r | /a | /s] [/t xxxx]

    No args    Turn off the gOS with no time-out or restart.
    /r         Shutdown and restart the gOS after 1 second.
    /a         Abort a system shutdown.
               This can only be used during the time-out period.
    /s         Marks the gOS for shutdown. Must be used when using /t.
               Otherwise does the same thing as no arguments.
    /t xxxx    Set the time-out period before shutdown to xxxx seconds.
               More than one use will overwrite prevoius timers.
               The valid range is 0-3600 (1 hour).
               Must be used with either /r or /s.
</pre>