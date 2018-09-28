# [Clang/LLVM](https://clang.llvm.org/compatibility.html) inline
compatible with gas as
`asm ("add %r0, %r1, %r2")`
# [Extended Asm](https://gcc.gnu.org/onlinedocs/gcc/Extended-Asm.html#Extended-Asm)
```
asm [volatile] ( AssemblerTemplate 
                 : OutputOperands 
                 [ : InputOperands
                 [ : Clobbers ] ])

asm [volatile] goto ( AssemblerTemplate 
                      : 
                      : InputOperands
                      : Clobbers
                      : GotoLabels)
```
# [Cook Book](http://www.ic.unicamp.br/~celio/mc404-s2-2015/docs/ARM-GCC-Inline-Assembler-Cookbook.pdf)
```
    // Single line asm
        asm volatile ("mov %0, %1, ror #1" : "=r" (result) : "r" (value));
    // Multi line asm
       asm volatile (
           "mov r0, #2 \n\t"
           "mov r1, #4 \n\t"
           "add %0, r1, r0 \n\t"
          : "=r" (result)
          :
          : "r0", "r1");
    // inline functions

    // asm files

```

