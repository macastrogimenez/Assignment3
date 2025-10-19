# Exercise 6.1

## Exercise 6.1.1

The `CasHistogram` class implements a lock-free histogram using an array of `AtomicInteger` bins, updated exclusively via `compareAndSet()` and `get()`.

- **State does not escape:**  
  The internal `AtomicInteger[] atomicArray` is declared `private final` and never returned or exposed outside the class. This ensures that no external code can modify or observe the internal state directly.

- **Safe publication:**  
  All fields (`span` and `atomicArray`) are `final`. `span` is initialized when declared and atomicArray is initialized within the constructor before the object reference escapes. This guarantees visibility of the initialized state to all threads.

- **Immutable variables:**  
  The `span` field and the reference to `atomicArray` are immutable. Each individual `AtomicInteger`’s value can change, but the structure of the array itself cannot.

## Exercise 6.1.2

The `getAndClear(int bin)` method atomically retrieves and resets a bin’s count using a CAS loop:

```java
do {
    oldValue = atomicArray[bin].get();
} while (!atomicArray[bin].compareAndSet(oldValue, 0));
return oldValue;
```

Because the value is only replaced when the compare-and-set succeeds, no intermediate updates from other threads are lost. Thus, the combined “get and clear” operation behaves as if it were atomic, even under concurrent access.

## Exercise 6.1.3

See TestHistogram.java

# Exercise 6.2

## Exercise 6.2.1 - 6.2.4

See ReadWriteCASLock.java

## Exercise 6.2.5 - 6.2.6

See ReadWriteCASLockTest.java
