Fraus has multithreading capabilities and provides types and functions to do parallel computations. To use them, include `fraus/threads.h` (or `fraus/fraus.h`).

# Thread

`FrThread` is the type representing a thread. It is used to launch an `FrThreadProc` procedure, which is defined as

``` c
typedef int(*FrThreadProc)(void* pData);
```

## Creation

The first step to use a thread is to create it:
``` c
FrResult frCreateThread(FrThread* pThread, FrThreadProc proc, void* pArg);
```
- `pThread` must be a valid pointer to a `FrThread`
- `proc` must be a valid `FrThreadProc`
- `pArg` must be a valid pointer to some data or `NULL`

This creates the thread and also starts executing the procedure. `pArg` is passed to `proc`.

## Joining

Every created thread should return before exiting the main thread. This can be achieved by joining any created thread:
``` c
FrResult frJoinThread(FrThread thread, int* pReturnValue);
```
- `thread` must be a valid thread to join
- `pReturnValue` must be a valid pointer to store the value returned by the `proc` of thread, or `NULL`

This suspends execution of calling thread until `thread` returns.

It is also possible to query the number of hardware logical threads with the following function:
``` c
uint32_t frGetNumberOfLogicalCores();
```

# Mutex

`FrMutex` is the type representing a mutex. It is used to prevent concurrent accesses to resources.

## Creation

The first step to use a mutex is to initialize it:
``` c
FrResult frInitializeMutex(FrMutex* pMutex);
```
- `pMutex` must be a valid pointer to a `FrMutex`

This initializes the mutex pointed to by `pMutex`.

## Locking

Once it is initialized, a mutex can be locked with
``` c
FrResult frLockMutex(FrMutex* pMutex);
```
- `pMutex` must be a valid pointer to a previously initialized `FrMutex`

This blocks the calling thread until the pointed mutex can be locked.

## Unlocking

To unlock the mutex, use
``` c
FrResult frUnlockMutex(FrMutex* pMutex);
```
- `pMutex` must be a valid pointer to a previously initialized `FrMutex` that was previously locked by the calling thread

This unlocks the pointed mutex.

## Destroying

Once the mutex is finished being used, it must be destroyed with
``` c
FrResult frDestroyMutex(FrMutex* pMutex);
```
- `pMutex` must be a valid pointer to a previously initialized `FrMutex` that is not currently locked by any thread

This destroys the pointed mutex.

# Condition variable

`FrConditionVariable` is the type representing a condition variable. It can be used to suspend and resume the execution of threads depending on some condition.

## Creation

The first step to use a condition variable is to initialize it:
``` c
FrResult frInitializeConditionVariable(FrConditionVariable* pConditionVariable);
```
- `pConditionVariable` must be a valid pointer to a `FrConditionVariable`

This initializes the condition variable pointed to by `pConditionVariable`.

## Waiting

Once it is initialized, a condition variable can be waited on with
``` c
FrResult frWaitConditionVariable(FrConditionVariable* pConditionVariable, FrMutex* pMutex);
```
- `pConditionVariable` must be a valid pointer to a previously initialized `FrConditionVariable`
- `pMutex` must be a valid pointer to a previously initialized `FrMutex`

When the mutex is unlocked, the calling thread takes ownership of it before switching to the waiting state. It then immediatly unlocks the mutex and will unlock it again once it is signaled.

## Signaling

The following function can be used to signal one waiting thread:
``` c
FrResult frSignalConditionVariable(FrConditionVariable* pConditionVariable);
```
- `pConditionVariable` must be a valid pointer to a previously initialized `FrConditionVariable`

This will get one thread waiting on the pointed condition variable to resume execution.

## Broadcasting

The following function can be used to signal all waiting threads:
``` c
FrResult frBroadcastConditionVariable(FrConditionVariable* pConditionVariable);
```
- `pConditionVariable` must be a valid pointer to a previously initialized `FrConditionVariable`

This will get all threads waiting on the pointed condition variable to resume execution.

## Destroying

Once the condition variable is finished being used, it must be destroyed with
``` c
FrResult frDestroyConditionVariable(FrConditionVariable* pConditionVariable);
```
- `pConditionVariable` must be a valid pointer to a previously initialized `FrConditionVariable` that is not currently waited on by any thread

This destroys the pointed condition variable.
