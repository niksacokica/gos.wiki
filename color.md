Sets the default console foreground and background colors.

# Help

COLOR [attr]

  attr        Specifies color attribute of console output

Color attributes are specified by TWO hex digits -- the first
<br>corresponds to the background; the second the foreground.  Each digit
<br>can be any of the following values:

   0 = Black       8 = Gray<br>
   1 = Blue        9 = Light Blue<br>
   2 = Green       A = Light Green<br>
   3 = Aqua        B = Light Aqua<br>
   4 = Red         C = Light Red<br>
   5 = Purple      D = Light Purple<br>
   6 = Yellow      E = Light Yellow<br>
   7 = White       F = Bright White

If no argument is given, this command restores the color to what it was when command prompt started.
<br>Doesn't do anything if foreground and background color are the same value