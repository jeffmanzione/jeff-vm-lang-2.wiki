The sync module provides a few useful classes:

* `Mutex`: Acts like a [mutex](https://en.wikipedia.org/wiki/Lock_(computer_science)).
* `Semaphore`: Acts like a [semaphore](https://en.wikipedia.org/wiki/Semaphore_(programming)).
* `RWLock`: Acts like a [reader-writer lock](https://en.wikipedia.org/wiki/Readers%E2%80%93writer_lock).
* `AtomicInt`: Like a regular Int except it is immune to data races.
* `Thread`: Executes function provided as argument in a separate thread and does not block the calling thread.
* `Future`: Represents the result of an asynchronous computation.
* `ThreadPoolExecutor`: Manages a preallocated pool of threads and accepts asynchronous units of computation for execution.

It also provides some utility functions:
* `sleep(duration_ms)`: Sleeps the current thread for `duration_ms` milliseconds.
* `num_cpus()`: Returns the estimated number of processors of the machine. 