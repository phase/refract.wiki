**Portals** are made with `Ø` and `O` (`Ø` can be obtained 
on OSX/iOS with `alt-shift-o`).

```
Ø1nO;
```

This program prints one forever. `Ø` sets the portal to it's position and `O` sets the position to the portal's position. `Ø` isn't needed in this example, as the portal position always starts at `(0,0)`.

```
v
\112=?Ø
      >n;
\232)?Ø
O     >n;
```

Movement starts down and it pushes `1`, `2`, and `2` to the stack. It then checks if `1` and `2` are equal. If they are, set the portal at that position. The next check fires because 3 is greater than 2, and the portal is set there. Movement then goes back downward and we hit `O`. Movement is kept when traveling through portals, so we go to the second `Ø` and print 2.