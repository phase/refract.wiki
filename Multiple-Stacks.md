**Multiple Stacks** can be useful when you want to modify a small amount of data without effecting everything.

To make a new stack, you use the `[` command. This will pop a value off the first stack and get that amount from the first stack. Ok, let's use an example.

```
0 1 2 3[;
```

This takes `0`, `1`, and `2` from "*stack 1*" and puts then on "*stack 2*" because the top of the stack was `3` when `[` was called.