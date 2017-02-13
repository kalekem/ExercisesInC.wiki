#Chapter One: Compilation

**1) Give an example of a feature common in interpreted languages that is rare in compiled languages.**

Interpreted languages support dynamic types, a feature that's absent in compiled languages. Compiled languages are limited to static types. In other words, in interpreted languages, the type of variable is assigned during run-time while in compiled languages, the variable is assigned at compile time

**2) Name two advantages of static typing over dynamic typing.**

Static typing (compiled languages) generally run faster than dynamic (interpreted languages) because error checking in static typing don't happen at run time. 

Static typing (compiled languages) also save space and memory as variable types are declared at compile time. In dynamic languages, variable names are stored in memory while the program runs and are often accessible by the program. 

**3) Give an example of a static semantic error.**

int name = "Cleophas"

**4) What are two reasons you might want to turn off code optimization?**

Turning off optimization makes debugging easier. It also reduces the compilation time. 


**5) When you run gcc with -S, why might the results look different on different computers?**

Running gcc with -S flag tells the program to generate a human readable assembly code that is different based on the machine you're using. The output code file is stored in .s file i.e. hello.s. 

**6) If you spell a variable name wrong, or if you spell a function name wrong, the error messages you get might look very different. Why?**

The error messages might be different because the steps in the compilation process that are linked together closely to the error may not be correct. 

**7) What is a segmentation fault?**

It's an error that happens when you try to read or write from an incorrect location in memory

