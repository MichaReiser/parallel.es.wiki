# Thread Pool Architecture

This document describes the overall architecture of the thread pool and the scheduling of tasks onto those. The document does neither describe the complete nor exact api. The task model is described in [Task Model](./Task%20Model)

![Thread Pool Overview](../raw/master/doc/Thread%20Pool.png)

## IThreadPool
The Thread pool provides mainly two functions for scheduling tasks onto a background worker. The `schedule` function accepts a function and the thread pool is responsible that the function is made available on the background worker. The second `scheduleTask` function allows the caller to define the task himself. This allows to schedule more complex functions onto the background worker.

The thread pool needs to implement a scheduling for the case that there are more tasks queued then background workers available. The `DefaultThreadPool` — implementation used by default — uses a fair FIFO Queue to store not yet scheduled tasks.

## IWorkerThreadFactory
The `IWorkerThreadFactory` abstracts the actual used background worker implementation. The implementation may vary, depending on the environment, e.g., Web Workers in the browser, child process in nodejs or any other… The factory is used by the `IThreadPool` to spawn new background workers. 

Currently only the `BrowserWorkerThreadFactory` exists that creates `BrowserWorkerThread`s.

## IWorkerThread
Facade for the background worker that resists in the main thread. The facade allows to schedule a task on this specific background worker or to stop the worker. 

Currently only the `BrowserWorkerThread` implementation exists. The `BrowserWorkerThread` uses a Web Worker to perform the actual computation and acts as a facade to the `BrowserWorkerSlave` running on the Web Worker — not sharing any memory. The communication between `BrowserWorkerThread` and `BrowserWorkerSlave` is based on messaging. 

## DynamicFunctionRegistry
If a function is passed to `IThreadPool.schedule`, the function must be made available on the instance performing the computation, e.g., the `BrowserWorkerSlave`. The dynamic function registry stores the function definitions (serialized function) and assigns a unique id to each function. The unique id is used to identify scheduled function and allows to retrieve the function definition from the registry.  

## SlaveFunctionCache
Stores all known functions for this worker slave instance. The worker uses the cache to resolve a function — given the unique function id. If the function id does not yet exist, then the function is requested from the `BrowserWorkerThread`, that uses the `DynamicFunctionRegistry` to retrieve the definition. The function is then stored in the cache for later use. Storing the functions for later use has the advantage that JIT optimizations not need to be performed every time the same function is scheduled onto the same background worker.

