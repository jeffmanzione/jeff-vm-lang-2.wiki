The sync module provides a few useful classes:

* `AtomicInt`: Like a regular integer except it is immune to data races.
* `Thread`: Executes function provided as argument in a separate thread and does not block the calling thread.
* `Mutex`: Acts like a [mutex](https://en.wikipedia.org/wiki/Lock_(computer_science)).
* `Semaphore`: Acts like a [semaphore](https://en.wikipedia.org/wiki/Semaphore_(programming)).
* `RWLock`: Acts like a [reader-writer lock](https://en.wikipedia.org/wiki/Readers%E2%80%93writer_lock).

It also provides some utility functions:
* `sleep(duration_ms)`: Sleeps the current thread for `duration_ms` millis
* `num_cpus()`: Returns the estimated number of processors of the machine. 