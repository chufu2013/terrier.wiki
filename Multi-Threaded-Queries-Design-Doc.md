# Multi-Threaded Queries

## Overview
The current terrier system’s execution engine only supports single-threaded versions of operators like sequential scan, hash join, aggregate, etc. The project works on providing multi-threaded functionalities starting with sequential scan. After integrating the project, the execution engine will be able to generate tpl codes which invokes multiple threads to concurrently produce outputs for the upper level operator (output operator in this case).


## Scope
This project can be mainly divided into two components. First component is ParallelScan on C++ side, where each thread worker will only scan a part of the data table. The second component is to support the compilation of ParallelScan on the codegen side.
* **Parallel Scan**:  
The parallel scan on C++ side needs to partition the table, which requires changes to DataTable and SqlTable(which will invoke functions in DataTable). Also TableVectorIterator needs to invoke the scan function with a given range of blocks. The ParallelScan function that creates and distributes work to multiple threads is also implemented inside TableVectorIterator. As a result, following files were changed:  

* **Codegen**:  
We followed along the whole codegen and compilation process of a sequential scan query and the listed files are what we’ve been modifying. To get to the goal of building an executable_query, the system lets the compiler produce the pipeline function, generate the main tpl function, and then compile the bytecode. This is the main structure of tpl codegen and compilation, and the main files involved are listed below. Notice that currently we’re just modifying other operators in order to comply with the function signature in the parent class. The only operator we’re working on is seq_scan_translator.


## Architectural Design
>Explain the input and output of the component, describe interactions and breakdown the smaller components if any. Include diagrams if appropriate.

## Design Rationale
For ParallelScan, we choose to use TBB to take care of concurrent scan instead of developing our own threadPoolManagerm, since it’s more straightforward and meets what we needed. We used tbb::blocked_range to decide the partition of table, and use tbb::parallel_for to invoke multiple thread workers to perform the scan within a specified block range. Each thread will have its own TableVectorIterator and ProjectedColumn.  
Currently all threads will write to a shared parent output operator, which acquires a lock on its buffer. An alternative approach is to have each thread writing to its own buffer and combine them together afterwards. This can be a potential improvement that we need to research more after getting the pipeline running first.


## Testing Plan
* ParalleScan  
In order to verify the correctness of the ParallelScan implementation, we tested the correctness of scan in a range of a block to ensure the partition is correct. Then we compared whether the output of single thread scan and concurrent thread scan are consistent.
The scan time for multiple workers and a single worker will be compared in order to evaluate the performance of this implementation. 
* Codegen  
We will use existing tests to verify the correctness of parallel tpl compilation.


## Trade-offs and Potential Problems
One of the potential problems of current implementation is that the DataTable uses a std::list to store all RawBlock, which don’t support random access for the Iterator. To perform a range scan on current implementation, each thread has to traverse the list until they reach the specified start position, then perform the scan. This could be a potential bottleneck when too many blocks are stored in the list. Under that situation, some threads might spend more time on traversing the list. There are two possible solutions, one is to change the current data structure to allow the random access for SlotIterator, the second is to see whether parallel scan can be integrated with NUMA Aware Thread Pool so that instead of scanning different parts of block list, concurrent scan on different NUMA region is performed.


## Future Work
1. Connecting the C++ and Codegen components by modifying interfaces throughout the whole tpl codegen process 
2. Integrate with NUMA thread pool
3. Add the support to other translators

