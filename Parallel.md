# Parallel

The parallel implementation makes heavy use of the [Thread Pool Infrastructure](./Thread%20Pool%20Architecture.md). It is mainly a convenience api that automatically splits the work to have a greater benefit of the available computation hardware. 

![Parallel](./doc/Parallel.png)

## IParallel
Main facade that allows to create `IParallelChain` objects. The api is descriptive.

## IParallelChain
Allows to configure the operations to perform for a `IParallelJob` in a descriptive way. 

```js
parallel
	.range(10)
	.map(i => i * 2)
	.then(result => console.log(result));
```

Each chained method returns a new `IParallelChain` instance that represents the operations to perform up to this *moment*. The result of a chain can be accessed using `then`, `catch` or `subscribe`. 

## ParallelChainImpl
Implementation of the `IParallelChain`. Uses an internal `IParallelChainState` to distinguishes if the chain has not yet been scheduled (`PendingParallelChainState`), the parallel job is scheduled — maybe even complete — (`ScheduledParallelChainState`) or if the chain needs to wait for another chain to complete in advance (`DependentParallelChainState`).

## IParallelJobScheduler
Splits the work of a `IParallelJob’ into ‘ITask’ of reasonable size and schedules them onto the ‘IThreadPool’. 

## IParallelJob
Description of a parallel job — with all its operations.