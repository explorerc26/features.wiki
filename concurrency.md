Defining a thred in two ways - implementing runnable or extending Thread. First method still you need to use thread constructor and call start method.

Thread has two constructors default and other one takes Runnable.

Thread()
Thread(Runnable)
Thread(Runnable, String)
Thread(Runnable, AccessControlContext)
Thread(String)
Thread(ThreadGroup, Runnable)
Thread(ThreadGroup, Runnable, String)
Thread(ThreadGroup, Runnable, String, long)
Thread(ThreadGroup, String)

multi core?  Java 7 there is fork/join framework to make use of multiple cores.
http://softwareengineering.stackexchange.com/questions/181157/how-to-program-thread-allocation-on-multicore-processors
http://stackoverflow.com/questions/4436422/how-does-java-makes-use-of-multiple-cores






