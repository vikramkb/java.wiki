# Atomic Types
## Example demonstrating issue without using atomic types 
### Problem
Counters are required for different purposes in programming. This example is trying to manage different counters  in multi threading environment. But you could clearly observe the issue as increment and decrements operations does not work as expected.

### About Program
The class Count1 managing integer, boolean and long counters. Different threads trying to do equal number of increments and decrements. Ideally the counters should be in same state as the initial values. In this program, 100 threads trying to 5000 increments and 5000 decrements in parallel. Clearly observe that the final output of int, boolean, long counter did not print the values they were initialized.

### output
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


 

## Example fixing the issue with atomic types 
