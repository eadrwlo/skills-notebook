---
title: Locks and Thread Safety
parent: Threads
nav_order: 2
---

# Using Locks to Ensure Thread Safety in Python

When multiple threads modify a shared variable, we need to **synchronize access** to avoid race conditions.  
Python provides a simple mechanism for this: the `threading.Lock`.

In this example, we’ll demonstrate how two threads increment the same counter safely by using a lock.

---

## Full Example

```python
import threading
from threading import Thread


class Counter:
    def __init__(self, lock: threading.Lock):
        self.value = 0
        self.lock = lock

    def increment(self):
        with self.lock:
            self.value += 1


def increase_counter(counter: Counter):
    id = threading.get_native_id()
    print(f"Before in thread {id}: ", counter.value)
    for _ in range(1_000_000):
        counter.increment()
    print(f"After in thread {id}: ", counter.value)


def main():
    lock = threading.Lock()
    counter = Counter(lock)
    t1 = Thread(target=increase_counter, args=(counter,), name="Thread-1-Adrian")
    t2 = Thread(target=increase_counter, args=(counter,), name="Thread-2-Maria")
    t2.start()
    t1.start()
    t1.join()
    t2.join()
    print("Counter: ", counter.value)


if __name__ == '__main__':
    main()
