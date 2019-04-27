# Data Types

To the computer, on the lowest level everything is a number in some memory cell.

Programming languages allow you to use smaller or larger numbers,
from just 0 or 1 (often represented as a 'boolean' false/true),
through various sizes of whole numbers (short, int, long)
to floating point numbers (float, double).

Text is internally also represented as a number,
which you can see in the `jshell` by trying this:
```
'A'
'A' + 0
(int) 'A'
(int) ' '  // Space
(char) 65
(char) 97
```

The `String` class wraps a bunch of characters.

See 
https://github.com/team2393/FRC/blob/master/src/main/java/first/Types.java
for an example of using the various types.