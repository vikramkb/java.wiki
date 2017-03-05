### File Name
[master/Threads/src/atomic/AtomicTypes.java]( https://github.com/vikramkb/java/blob/master/Threads/src/atomic/AtomicTypes.java )

### Problem
Refer ["without using atomic types example"](https://github.com/vikramkb/java/wiki/Example-demonstrating-issue-without-using-atomic-types) page for the issue.

### About Program
The class Count managing integer, boolean and long counters. Different threads are trying to do equal number of increments and decrements. The counters should be in same state as the initial values. In this program, 100 threads are trying to do 5000 increments and 5000 decrements in parallel. Observe that the final values of counters is same as the initial values. This can only happen all increments and decrements happen in atomic way.

### Solution
For integers, use getAndIncrement() and getAndDecrement() of AtomicInteger class. These methods make sure that increments/decrements does by single thread at a time.

Java 1.5 introduced Atomic Types using which the operations can be performed in atomic way. 
Refer [java.util.concurrent.atomic](https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/atomic/package-summary.html) package for the available atomic types.

### output
Run "AtomicTypes" class. The final values of counters should be same as their initial values.

Initial values before thread operations<br>
Atomic int count = 100<br>
Atomic bool status = false<br>
Atomic long count = 200<br>

Should be same as initial values after same number of increments and decrements<br>
Atomic int count = 100<br>
Atomic bool status = false<br>
Atomic long count = 200<br>

Atomic int count = 100<br>
Atomic bool status = false<br>
Atomic long count = 200<br>

Atomic int count = 100<br>
Atomic bool status = false<br>
Atomic long count = 200<br>


Process finished with exit code 0