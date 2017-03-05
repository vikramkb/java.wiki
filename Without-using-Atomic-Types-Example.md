### File Name
[master/java/Threads/src/atomic/WithOutAtomicCount.java](https://github.com/vikramkb/java/blob/master/Threads/src/atomic/WithOutAtomicCount.java)

### Problem
Counters are required for different purposes in programming. This example is trying to manage different counters  in multi threading environment. But you could clearly observe the issue as increment and decrements operations does not work as expected.

### About Program
The class Count1 managing integer, boolean and long counters. Different threads are trying to do equal number of increments and decrements. Ideally the counters should be in same state as the initial values. In this program, 100 threads are trying to do 5000 increments and 5000 decrements in parallel. Clearly observe that the final output of int, boolean, long counter did not print the values they were initialized.

### The main issue in the program
`intCount = intCount + 1` <br>
In process of incrementing the variable, several operations required like reading, increment logic then writing the incremented value to same variable. There is a possibility that multiple threads can read the same value then both increment/decrements the variable and write the final value to same variable. In process, the program doesn't manage the increment and decrements atomic way.

### output
Run "WithOutAtomicCount" class. The output might be different.

Initial values before thread operations

Non atomic int count = 100<br>
Non atomic bool status = true<br>
Non atomic long count = 200<br>

Should be same as initial values after same number of increments and decrements<br>
Run multiple types. If you are lucky sometimes you may get expected values.<br>

Non atomic int count = 108<br>
Non atomic bool status = false<br>
Non atomic long count = 197<br>

Non atomic int count = 108<br>
Non atomic bool status = false<br>
Non atomic long count = 197<br>

Non atomic int count = 108<br>
Non atomic bool status = false<br>
Non atomic long count = 197<br>


Process finished with exit code 0