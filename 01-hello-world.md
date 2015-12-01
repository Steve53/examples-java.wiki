View the [source code](/Steve53/examples-java/blob/master/01-hello-world/HelloWorld.java).


Compile and run:

    javac hello-world.java
    java HelloWorld

Compile and run under the debugger:

    javac -g hello-world.java
    jdb HelloWorld

Prints a Hello World message.

    class HelloWorld {

      public static void main(String[] args) {
        System.out.println("Hello World!");
      }

    }

Debugging

    jdb HelloWorld
    Initializing jdb ...
    > stop in HelloWorld.main
    Deferring breakpoint HelloWorld.main.
    It will be set after the class is loaded.
    > run
    run HelloWorld
    Set uncaught java.lang.Throwable
    Set deferred uncaught java.lang.Throwable
    > 
    VM Started: Set deferred breakpoint HelloWorld.main
    Breakpoint hit: "thread=main", HelloWorld.main(), line=4 bci=0
    4        System.out.println("Hello World!");
    main[1] 

    main[1] methods HelloWorld
    ** methods list **
    HelloWorld <init>()
    HelloWorld main(java.lang.String[])
    ...
    main[1] threads
    Group system:
      (java.lang.ref.Reference$ReferenceHandler)0x15e Reference Handler cond. waiting
      (java.lang.ref.Finalizer$FinalizerThread)0x15d  Finalizer         cond. waiting
      (java.lang.Thread)0x15c                         Signal Dispatcher running
    Group main:
      (java.lang.Thread)0x1                           main              running (at breakpoint)
    main[1] 
    main[1] where
      [1] HelloWorld.main (HelloWorld.java:4)

In another terminal:

    sudo apt-get gdb

    ps -C jdb
    PID TTY          TIME CMD
    11370 pts/0    00:00:00 jdb

    sudo gdb -p 11370

    (gdb) info proc mappings
    process 11370
    Mapped address spaces:
          Start Addr           End Addr       Size     Offset objfile
            0x400000           0x401000     0x1000        0x0 /usr/local/jdk1.7.0_79/bin/jdb
            0x600000           0x601000     0x1000        0x0 /usr/local/jdk1.7.0_79/bin/jdb
           0x1780000          0x17a1000    0x21000        0x0 [heap]
          0xc1000000         0xc12a0000   0x2a0000        0x0 
          ...
      0x7f7aba03e000     0x7f7aba189000   0x14b000        0x0 [stack:11372]
      0x7f7aba189000     0x7f7aba349000   0x1c0000  0x39f7000 /usr/local/jdk1.7.0_79/jre/lib/rt.jar
      ...
      0x7f7aba770000     0x7f7aba78a000    0x1a000        0x0 /usr/local/jdk1.7.0_79/jre/lib/amd64/libzip.so
      ...
      0x7f7abb1c7000     0x7f7abb1f0000    0x29000        0x0 /usr/local/jdk1.7.0_79/jre/lib/amd64/libjava.so
      0x7f7abb1f0000     0x7f7abb3f0000   0x200000    0x29000 /usr/local/jdk1.7.0_79/jre/lib/amd64/libjava.so
      ...



