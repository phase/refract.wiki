**Multiple Stacks** can be useful when you want to modify a small amount of data without affecting everything.

To make a new stack, you use the `[` command. This will pop a value off the first stack and get that amount from the first stack. Ok, let's use an example.

```
0 1 2 3[;
```

This takes `0`, `1`, and `2` from "*stack 1*" and puts then on "*stack 2*" because the top of the stack was `3` when `[` was called. You can use all the normal operations like `r`everse and pop, but they will only affect the values on the current stack.

Once you are done with your stack, you can merge the values back to the original stack with `]`. It takes the current stack and merges it with a stack whose *id* is one less then the current, so they're not always being merged to *stack 1*.


```
12345 3[  r  ] rnnnnn;
```

* Numbers 1-5 are pushed onto the first stack. 
* A second stack is created, pulling 3 values from the first stack. 
* The second stack is reversed. 
* The second stack is removed, putting its values back to the first stack. 
* Output: 12543. The top three values were reversed!


```
12345 3[r 2[r]] rnnnnn;
```

* Numbers 1-5 are pushed onto the first stack. 
* A second stack is created, pulling 3 values from the first stack. 
* The second stack is reversed.
* A third stack is created, pulling 2 values from the first stack.
* The third stack is reversed.
* The third stack is removed, putting its values back to the second stack.
* The second stack is removed, putting its values back to the first stack. 
* Output: 12534. This is a really long way to do `@@`