2D languages are completely different from normal languages. Each character represents a function or operation, and the way the characters are read depends on the direction the interpreter is reading them from.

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