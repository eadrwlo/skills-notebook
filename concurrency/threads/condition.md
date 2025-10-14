---
title: Condition Variables and Thread Coordination
parent: Threads
nav_order: 3
---

# Thread Synchronization with Condition Variables in Python

Sometimes, threads need to wait for a certain condition before proceeding—like a consumer waiting for a producer to add items to a queue. Python’s `threading.Condition` lets you coordinate threads efficiently, allowing them to wait and be notified when something changes.

In this example, we’ll demonstrate a classic producer-consumer scenario using a condition variable.

---

## Full Example

```python
import threading
import time
from time import sleep


def producer(condition: threading.Condition, items: list):
    print(f"Producer started")
    sleep(20)
    for i in range(10):
        with condition:
            items.append(i)
            print(f"Item {i} is produced!")
            condition.notify()
        time.sleep(1)

    with condition:
        print(f"Finished producing items!")
        items.append(None)
        condition.notify()


def consumer(condition: threading.Condition, items: list):
    print(f"Starting consumer.")
    sleep(2)
    while True:
        with condition:
            while not items:
                print(f"Consumer is waiting for items.")
                if (condition.wait(timeout=10)):
                    print("Notify received!")
                else:
                    print("Timed out. Waiting next 10s!")
            item = items.pop(0)
            if item is None:
                print(f"None object received which means no more data to procees! Breaking...")
                break
            print(f"Consumer received: {item}")
        time.sleep(2)

def consumer_waiting_for(condition: threading.Condition, items: list):
    print(f"Starting consumer.")
    sleep(2)
    while True:
        with condition:
            print(f"Consumer is waiting for items.")
            if (condition.wait_for(lambda: len(items) > 0, timeout=10)):
                print("Notify received!")
            else:
                print("Timed out. Waiting next 10s!")
                continue
            item = items.pop(0)
            if item is None:
                print(f"None object received which means no more data to procees! Breaking...")
                break
            print(f"Consumer received: {item}")
        time.sleep(2)



def main():
    condition = threading.Condition()
    items = []
    producer_thread = threading.Thread(target=producer, args=(condition, items))
    consumer_thread = threading.Thread(target=consumer_waiting_for, args=(condition, items))
    producer_thread.start()
    consumer_thread.start()

    producer_thread.join()
    consumer_thread.join()

if __name__ == "__main__":
    main()
```

---

## Output

Example output from running the program:

```
Producer started
Starting consumer.
Consumer is waiting for items.
Timed out. Waiting next 10s!
Consumer is waiting for items.
Item 0 is produced!
Notify received!
Consumer received: 0
Item 1 is produced!
Consumer received: 1
Item 2 is produced!
Item 3 is produced!
Consumer received: 2
Item 4 is produced!
Item 5 is produced!
Consumer received: 3
Item 6 is produced!
Item 7 is produced!
Consumer received: 4
Item 8 is produced!
Item 9 is produced!
Consumer received: 5
Finished producing items!
Consumer received: 6
Consumer received: 7
Consumer received: 8
Consumer received: 9
None object received which means no more data to procees! Breaking...
```

---

## Explanation

Condition variables allow threads to wait for some state to change and be notified when it does. In this example:

- The **producer** waits 20 seconds, then produces 10 items, notifying the consumer each time.
- The **consumer** waits for items to appear, processing them as they arrive. If nothing arrives for 10 seconds, it prints a timeout message and waits again.
- When the producer is done, it appends `None` to signal the consumer to exit.

The key part is:

```python
with condition:
	while not items:
		condition.wait(timeout=10)
	item = items.pop(0)
```

This ensures the consumer only proceeds when there’s something to consume, and the producer notifies the consumer when new items are available.

### Thread flow

1. The consumer starts and waits for items.
2. The producer starts, waits 20 seconds, then produces items one by one, notifying the consumer each time.
3. The consumer wakes up, processes items, and repeats until it receives `None`.
4. Both threads finish cleanly.

---

## Key Takeaways

✅ Use `threading.Condition()` to coordinate threads that need to wait for certain events or states.
✅ Always use `with condition:` to acquire the lock before waiting or notifying.
✅ Condition variables are perfect for producer-consumer, resource pools, and similar coordination patterns.

---

Next: [Thread Communication with Events](./events.md)
---
title: Condition object
parent: Threads
nav_order: 2
---

# Using Condition to Ensure Thread Safety in Python
