**1) What abstractions do file systems provide? Give an example of something that is logically true about files systems but not true of their implementations.**

The difference between files and persistent storage is that files are byte-based while persistent storage is block-based. This means that the C library provides the abstraction of a file system that maps from the file names to stream of bytes. The reality, however, is that the operating system translates the file byte-based operations into block-based on storage devices. In other words, file system abstraction is built on top of storage devices that are organized in blocks. 

**2) What information do you imagine is stored in an OpenFileTableEntry?**

The OpenFileTableEntry also called File Control Block in DOS would store a file that’s being read. It keeps track of the amount of the information that has been read (file position). It also keeps track on whether the file is open for writing or reading and stores the information on the next character to be read. 

**3) What are some of the ways operating systems deal with the relatively slow performance of persistent storage?**

The operating system provides the following features to “fill in the gap”  of slow performance  between the main memory and persistent storage devices: Bock transfers, Prefetching, Buffering, and catching. These features do not change the behavior of the programs but they generally improve their performance. 

**4) Suppose your program writes a file and prints a message indicating that it is done writing.
Then a power cut crashes your computer. After you restore power and reboot the computer, you find that the file you wrote is not there. What happened?**

The message is lost because the program might  have stored the data in cache and not yet on disk before the power crash occurred. 

**5) Can you think of one advantage of a File Allocation Table over a UNIX inode? Or an advantage of a inode over a FAT?**

Compared to UNIX inodes, FATs can be scaled more. As you add more pointers, File Allocation Table increases as well. FAT also solves the problem of external fragmentation and the file size need no longer be fixed as we do not need to know the size of the file at the beginning of the file. 

**6) What is overhead? What is fragmentation?**

Overhead is the space taken  by data structures and used by the allocator while fragmentation is the unused space left by blocks that are partially unused or not used at all. 

**7) Why is the "everything is a file" principle a good idea? Why might it be a bad idea?**

“Everything is a file” principle is not only useful in file systems, but also in UNIX. The UNIX pipe, a simple form of interprocess communication can be set up so that output from one process is taken as input into another process. The first process in this case behaves like a file open for writing, so it can use C library functions like fputs and fprintf. It’s also a good principle in network communication where processes can read data from and write data to a socket using “file” handling functions. This reuse of file abstraction provides a great API for programmers making their lives easier. It also increases the versatility of the program. It’s however, a bad idea as it doesn’t work in all operating systems i.e Windows. 
