# File Name
[java/Threads/src/threadpools/ScheduledThreadPool.java](https://github.com/vikramkb/java/blob/master/Threads/src/threadpools/ScheduledThreadPool.java)

# What is Thread Pool?
Thread pool is a group of worker threads which can be reused to do the multiple tasks. Thread creation and destruction is costly operation. Using thread pool, many tasks can be executed with limited number of threads.

# Program
The Printer class is similar to printer. The print method is thread synchronized method to make sure one message is printed at a time. 

The main program does following things.<br>
`ScheduledExecutorService printTaskPool = Executors.newScheduledThreadPool(numThreads);` <br>
Creates scheduled thread pool with 2 threads.

`printTaskPool.schedule(new PrinterThread3("Hello - after 5 seconds"), 5000, TimeUnit.MILLISECONDS);`<br>
`printTaskPool.schedule(new PrinterThread3("Hello - after 2 seconds"), 2000, TimeUnit.MILLISECONDS);`<br>
`printTaskPool.schedule(new PrinterThread3("Hello - after 4 seconds"), 4000, TimeUnit.MILLISECONDS);`<br>
`printTaskPool.schedule(new PrinterThread3("Hello - after 3 seconds"), 3000, TimeUnit.MILLISECONDS);`<br>
`printTaskPool.schedule(new PrinterThread3("Hello - after 1 seconds"), 1000, TimeUnit.MILLISECONDS);`<br>

schedule() method in ScheduledExecutorService class takes 3 parameters. First parameter can be Runnable or Callable. In this case, it is Callable. Second and third parameter specifies schedule time. First task is scheduled to start after 5 seconds. Second task is to start after 2 seconds. Similarly other 3 tasks.

Expected to print the Hello message based on the scheduled time. 

`printTaskPool.shutdown();`<br>
Wait until all the tasks are completed before closing the thread pool.

# output
Started scheduled thread pool with 2 threads<br>
Check the order of print tasks in code and in output<br>
Thread pool will shutdown as soon as all the print tasks competed<br>
Thread id : 11 Hello - after 1 seconds<br>
Thread id : 10 Hello - after 2 seconds<br>
Thread id : 11 Hello - after 3 seconds<br>
Thread id : 10 Hello - after 4 seconds<br>
Thread id : 11 Hello - after 5 seconds<br>

Process finished with exit code 0

# output explained
Observe that the messages are printed according to their scheduled time instead of the order mentioned in code.