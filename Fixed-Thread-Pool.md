# File Name
[java/Threads/src/threadpools/ThreadPool.java](https://github.com/vikramkb/java/blob/master/Threads/src/threadpools/ThreadPool.java)

# What is Thread Pool?
Thread pool is a group of worker threads which can be reused to do the multiple tasks. Thread creation and destruction is costly operation. Using thread pool, many tasks can be executed with limited number of threads.

# Program
The Printer class is similar to printer which prints the message at a time. The print method is thread synchronized method. 

The PrinterThread sends the message to print method of Printer class when the thread is started.
