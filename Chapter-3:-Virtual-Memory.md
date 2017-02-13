
**1) The Georgian alphabet has 33 letters. How many bit are needed to specify a letter?**

With 5 bits, you can store 2^5 = 32 values/letters, so it’s not enough. With 6 bits you can store 2^6 = 64 values, so 6 bits is enough for 33 letters with some values left over. 
log2(33) = 5.04439411936 = 6 bits

**2) In the UTF-16 character encoding, the binary representation of a character can take up to 32 bits. Ignoring the details of the encoding scheme, how many different characters can be represented?**

2^16 = 65536
65536/32 = 2048
=> 2048

**3) What is the difference between "memory" and "storage" as defined in Think OS?**

Memory - main memory (RAM) is usually volatile i.e. its contents are lost when the computer shuts down while storage - hard disk drive (HDD) or solid state drive (SSD) are non-volatile and therefore can be used for a long-term storage.

**4) What is the difference between a GiB and a GB? What is the percentage difference in their sizes?**

GiB stands for “gibibyte” - 2^30 bytes while GB stands for “gigabyte” - 10^9 bytes. 
GiB is measured in binary units while GB is measured in decimal. 
Percentage difference =>  2^30/10^9 => 1.073741824 =>  1 - 1.073741824 = 7.4%

**5) How does the virtual memory system help isolate processes from each other?**

Virtual memory uses virtual addresses i.e. when a program reads and writes values in memory, the virtual memory generates virtual address. The operating system then helps the hardware to translate these virtual addresses to physical addresses before accessing the main memory. This translation happens on a per-process basis, such that even if two processes generate the same virtual address, they would map to different locations in the physical memory. In other words, a process cannot access data belonging to another process, because there is no virtual address it can generate that maps to physical memory allocated to another process. 

**6) Why do you think the stack and the heap are usually located at opposite ends of the address space?**

Stack and heap are located at the opposite ends of the address space because they both change their sizes during the execution of a process. By placing them at the opposite ends, they can grow towards each other until when the allocated space is taken after which it may belong to the kernel in which a user reference may cause exception. 

**7) What Python data structure would you use to represent a sparse array?**

Dictionary - map values to specific positions and assume the rest are null/empty

**8) What is a context switch?**

It’s the mechanism by which an operating system interrupts a running process, saves its state , and then runs another process. 

#In this directory, you should find a subdirectory named aspace that contains aspace.c. Run it on your computer and compare your results to mine.

**1) Add a second call to malloc and check whether the heap on your system grows up (toward larger addresses).**

**2) Add a function that prints the address of a local variable, and check whether the stack grows down.**

**3) Choose a random number between 1 and 32, and allocate two chunks with that size.
How much space is there between them? Hint: Google knows how to subtract hexadecimal numbers.**

