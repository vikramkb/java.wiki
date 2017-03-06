# File Name
[java/Threads/src/threadpools/ThreadPool.java](https://github.com/vikramkb/java/blob/master/Threads/src/threadpools/ThreadPool.java)

# What is Thread Pool?
Thread pool is a group of worker threads which can be reused to do the multiple tasks. Thread creation and destruction is costly operation. Using thread pool, many tasks can be executed with limited number of threads.

# Program
The Printer class is similar to printer. The print method is thread synchronized method to make sure one message is printed at a time. 

The main program does following things.<br>
`ExecutorService printTaskPool = Executors.newFixedThreadPool(numThreads);` <br>
Creates fixed thread pool with 3 threads.

`for(int i = 0; i < 1000; i++) {`<br>
   `printTaskPool.submit(new Thread(new PrinterThread("Hello - task index = " + i)));`<br>
`}`<br>
Submitting 1000 printing tasks one by one with the message along with the task index. The 3 threads in thread pool starts the each thread one by one which eventually sends the message to print method of Printer class. The print method sleeps for 200 milliseconds before printing the message.

`Thread.sleep(2000);`<br>
`printTaskPool.shutdown();`<br>
After submitting all 1000 threads, sleep for 2 seconds. Then issue shutdown() method on Executor class. The shutdown method wait for all the submitted tasks to be completed but doesn't allow new tasks to be submitted.

`printTaskPool.awaitTermination(3000, TimeUnit.MILLISECONDS);`<br>
awaitTermination method wait for all the tasks to complete or timeout happens. In this case, wait for 3 seconds.

`printTaskPool.shutdownNow();`<br>
Finally call shutdownNow to stop all the running, waiting, new tasks submitted for the thread pool.

# output
Started thread pool with 3 threads <br>
Starting 1000 printing tasks with 3 threads <br>
11 Hello - task index = 0 <br>
13 Hello - task index = 1 <br>
15 Hello - task index = 2 <br>
13 Hello - task index = 4 <br>
11 Hello - task index = 3 <br>
13 Hello - task index = 6 <br>
15 Hello - task index = 5 <br>
13 Hello - task index = 8 <br>
11 Hello - task index = 7 <br>
Try shutdown: wait for all threads to complete for 3 second <br>
13 Hello - task index = 10 <br>
15 Hello - task index = 9 <br>
13 Hello - task index = 12 <br>
11 Hello - task index = 11 <br>
13 Hello - task index = 14 <br>
15 Hello - task index = 13 <br>
13 Hello - task index = 16 <br>
11 Hello - task index = 15 <br>
13 Hello - task index = 18 <br>
15 Hello - task index = 17 <br>
13 Hello - task index = 20 <br>
11 Hello - task index = 19 <br>
13 Hello - task index = 22 <br>
15 Hello - task index = 21 <br>
13 Hello - task index = 24 <br>
Enough. Shutdown thread pool anyway <br>
11 interrupted <br>
15 interrupted <br>
13 interrupted <br>
Oops. Can you guess the each print job status? No. It's not possible with Runnable <br>

# output explained
11, 13, 15 are the thread ids. Observe there are only 3 threads.

After shutdown the printing happened for 3 more seconds.

Finally shutdownNow method is called. Observe all three threads 11, 13 and 15 interrupted. Hence all remaining tasks can not be printed anymore.
