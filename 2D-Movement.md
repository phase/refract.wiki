**2D** languages are completely different from normal languages. Each character represents a function or operation, and the way the characters are read depends on the direction the interpreter is reading them from.

**refract** revolves around stacks and a register. We'll only use one stack for these examples.

```
v
2
n
```

`v` makes the interpreter start reading characters from the **grid** in the *down* direction. `2` is the next character hit, since we're reading downwards, and it pushes a `2` to the stack. `n` prints the top value of the stack as a number and pops it off. This program prints `2`.

```
v;<
< ^
```

This example shows code wrapping and more movement. `v` sends the direction downwards, `<` makes it go to the *left*, then we hit the edge of the grid. The grid is *wrapped*, so it wraps around to the character on the opposite side of the grid and keeps reading in the same direction, and `^` is read. `^` makes the direction *up* and we hit `<` which makes it go left again. `;` halts the program.

```
v
\1n
\2n
;
```

Mirrors reflect the direction and push it in the opposite way. `v` makes it go down and it hits `\`. It goes right and prints `1`, and then hits the mirror again and goes down. The next mirror makes it go right and it prints `2`. Hit the mirror again and the program ends.

Mirrors act differently depending on which way the are hit.

```
v
1
\2
```

The mirror makes a downwards movement go right.

```
>    v
\    2
1
^    <
```

The mirror makes an upwards movement move left and wrap around.

`x` makes it a random direction.

```
x1n;
23
n n
;  ;
```

This `x` can go to `1`, `2`, or `3`. It can also wrap around into the other places.

This is a simple random number generator.

```
v  <  <
 n n n
  567
>  x1n
  432
 n n n
^  <  <
```

`z` and `y` reflect the direction of movement base on where it hits the letter. The stacks are printed after each example (not taking into account that code starts at the top left and wraps around forever).

```
2
 2
  2
111z
```

**111222**


```
z222
 1
  1
   1
```

**111222**

```
z111
 2
  2
   2
```

**111222**

```
1
z
```

**11**

```
z
1
```

**11**

```
111y
  2
 2
2
```

**111222**

```
y111
 2
  2
   2
```

**111222**