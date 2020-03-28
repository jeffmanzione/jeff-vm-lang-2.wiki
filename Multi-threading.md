The sync module provides a few useful classes:

* `Mutex`: Acts like a [mutex](https://en.wikipedia.org/wiki/Lock_(computer_science)).
* `Semaphore`: Acts like a [semaphore](https://en.wikipedia.org/wiki/Semaphore_(programming)).
* `RWLock`: Acts like a [reader-writer lock](https://en.wikipedia.org/wiki/Readers%E2%80%93writer_lock).
* `AtomicInt`: Like a regular Int except it is immune to data races.
* `Thread`: Executes function provided as argument in a separate thread and does not block the calling thread.
* `Future`: Represents the result of an asynchronous computation.
* `ThreadPool`: Manages a preallocated pool of threads and accepts asynchronous units of computation for execution.

It also provides some utility functions:
* `sleep(duration_ms)`: Sleeps the current thread for `duration_ms` milliseconds.
* `num_cpus()`: Returns the estimated number of processors of the machine. 

## Thread
Methods:
* `Thread(fn, args=None)`: A constructor which takes an input function and arguments.
* `start()`: Starts asynchronous execution of the provided function and returns immediately.
* `wait(wait_duration_ms=INFINITE)`: Blocks until the thread's async task is completed.
* `get(wait_duration_ms=INFINITE)`: Blocks until the thread`s async task is completed and returns the result.

Example:
```
import io
import sync

list = [1,2,3,4,5]
t = sync.Thread(list -> list.collect((x,y) -> x+y), list).start()
do_something()
sum = t.get_result(sync.INFINITE)
io.println(sum)
```

Output:
```
15
```