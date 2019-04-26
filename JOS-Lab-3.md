## Trap Frame
Watch! Your! Width!
`push %ds`, for instance, WILL NOT DO WHAT YOU WANT!
It is a __32 bit register__, but the trap frame expects __16 bits__! Make sure to convert the registers. This will cause nasty bugs.

Use %ax to access %es and %ds, but __not before you push it onto the stack!__ The interrupt handler goes into that register! Use `pushw` to push 16-bit values
instead of 32-bit ones.

Triple, no, quadruple check your function to create a new pgdir. If you fuck it up, the monitor will likely not report a missing mapping (mine, for instance, reads `kern_pgdir`, but you WILL page fault).

Write and use the kernel monitor functions from lab 2! They're very useful.

Another super nasty bug is caused by marking interrupt vectors as "produced by kernel only". This means int 0x30 will try to run the `t_syscall` interrupt, but get rejected because it's running in ring 3 (as it should be), which in turn would cause a general protection fault...

Speaking of general protection faults - make sure to get your argument order straight! The assembler is very lax about what it puts together. If your `_alltraps` tries to modify a bad register, this will cause a general protection fault, which would make it jump to an interrupt handler, which would jump back to `_alltraps`, causing another fault, infinitely.

## System Calls
System calls assume `currenv` is real. This is because `currenv` IS real unless there is a kernel bug! System calls are by definition a way to give control back to the kernel from a user process. If the kernel is system calling itself...why would it do that?

## Fast system call challenge
MSR numbers are in hex (indicated by `H` at the end). Weird convention, but now we know.

Inline assembly tip: if you need to put a particular thing in a particular register, you can use constraints. Normally, a constraint would be something
alone the lines of `r` for "register" and `m` for "memory". There are, however, [machine-dependent constraints](https://gcc.gnu.org/onlinedocs/gcc/Machine-Constraints.html#Machine-Constraints), a relevant list of which is shown below:

|constraint|explanation  |
|----------|-------------|
|`a`       | eax register|
|`c`       | ecx register|
|`d`       | edx register|

Thus, if you wanted to write ASM that used a particular register:
```C
asm ("some assembly" : : "a" (eax));
```
