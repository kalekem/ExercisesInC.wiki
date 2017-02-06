#ThinkOS Chapter Two: Processes

**1) Give a real-world example of virtualization (ideally not one of the ones in the book).**

Virtualization is a process of creating a desirable illusion. A real world example would be when you live in a house where you use resources such as heater/AC, water, rent etc. If another person is added to the house nothing really changes - you both share the same resources in a beneficial way. This is just like adding more servers to the same physical server. 

**2) What is the difference between a program and a process?**

A process is a running program/ program in execution. It contains the text of a program, the data associated with the program, the state of any pending input/output operations and the hardware state of the program (data stored in registers, status information, and the program counter - indicates which program is currently running). On the other hand, a program is a set of instructions that perform a specific task and a process is entirely dependent on the execution of a program. 

**3) What is the primary purpose of the process abstraction? What illusion does the process abstraction create?**

Process abstraction help in simplifying something complicated. It allows users and other programmers to use powerful and complicated systems without having to know the details of their implementation. It gives the user the illusion that the their programs are running uninterrupted and ensures that as a user, you do not need to know the details of a particular software. 

**4) What is the kernel?**

Kernel is the part of the operating system that is responsible for core capabilities such as creating threads etc. 
It is also responsible for process, task, memory and disk management and is the part of the operating system that loads first and remains in the main memory.

**5) What is a daemon?**

Daemon is process that runs in the background and provide the operating system services. 

