**Blocks** can be made with `{}`.

```
{"hello world"r}h {o}phv
                   p;?m<
```

This creates a block called `h` that pushes "hello world" to the stack and `r`everses it. Then it creates another block called `p` that calls print. The `h` block is then called and movement goes downwards. Then we go left and halt the program if the stack is empty. Then we call `p` and print the top of the stack. It loops around and prints "hello world" using blocks!

Blocks can be assigned to any character and are checked before parsing each char.

```
{21+n;}__
```

This assigns the block to `_`, but it could be as abstract as a space.