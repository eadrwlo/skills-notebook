---
title: Concurrency
nav_order: 2
has_children: true
---

# Concurrency in Python

Concurrency is a programming concept that enables multiple tasks to be executed simultaneously. 

In Python, concurrency can be achieved through various approaches such as:
- threading,
- multiprocessing,
- and asynchronous programming.

 This blog explores the fundamentals of concurrency in Python, discusses common patterns and libraries, and provides practical examples to help you write faster and more scalable code.


## Important distinguishing points
- **Concurrency vs Parallelism**: Concurrency is about dealing with multiple tasks at once, while parallelism is about executing multiple tasks simultaneously. Python's Global Interpreter Lock (GIL) can limit true parallelism in multi-threaded programs, but concurrency can still be achieved through threading and asynchronous programming.
![alt text](image.png)
* Please take a note a most current Python version (3.14) which introduces subinterpreters that can help to overcome some of the GIL limitations.