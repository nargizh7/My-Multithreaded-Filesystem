### Multithreaded File System

This project contains a custom implementation of file system used to store, maintain, and reference meaningful data on a disk. The system provides an interface for programs to interact with data as abstract files, deriving usable information from raw disk data and managing the low-level operations of placing data onto the physical disk, core routines for file descriptor positioning and file renaming, alongside a concurrency model that distinguishes between reader and writer access. The architecture focuses on minimizing the critical path of execution by allowing non-conflicting operations on separate files to proceed in parallel.

#### Performance Data

* Achieved highest correctness score across 23 trace files while attaining a 20/20 performance rating based on work-to-span ratio analysis
* Eliminated all data races and optimized for concurrent reader access and solitary writer exclusion to maximize system throughput

#### Development and Tools

* Language: C
* Platform: Linux x86-64
* Verification: Lua-based interpreter

#### Academic Integrity Statement

In compliance with Carnegie Mellon University academic integrity policies, the source code for this project is maintained in a private repository. I am available to discuss the specific data points, performance results, and engineering trade-offs encountered during the development of this multithreaded file system.
