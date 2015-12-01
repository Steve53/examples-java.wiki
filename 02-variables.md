View the [source code](/Steve53/examples-java/blob/master/02-variables/Variables.java).

Compile and run:

    javac Variables.java
    java Variables

Compile and run under the debugger:

    javac -g Variables.java
    jdb Variables

Demonstrates declaring variables and printing their values.

Debugging

    javac -g Variables.java
    jdb Variables
    javac -g Variables.java 
    Initializing jdb ...
    > stop in Variables.main
    Deferring breakpoint Variables.main.
    It will be set after the class is loaded.
    > run
    run Variables
    Set uncaught java.lang.Throwable
    Set deferred uncaught java.lang.Throwable
    > 
    VM Started: Set deferred breakpoint Variables.main
    Breakpoint hit: "thread=main", Variables.main(), line=6 bci=0
    6        System.out.println("Variables\n");
    main[1] step
    ...
    main[1] step
    > 
    Step completed: "thread=main", Variables.main(), line=15 bci=52
    15        System.out.println("The rate is " + rate + ".");
    main[1] locals
    Method arguments:
    args = instance of java.lang.String[0] (id=389)
    Local variables:
    age = 62
    name = "Steve"
    rate = 3.4

In another terminal:

    sudo apt-get gdb

    ps -C jdb
    PID TTY          TIME CMD
    14576 pts/0    00:00:00 jdb

    sudo gdb -p 14576

    process 14576
    Mapped address spaces:
          Start Addr           End Addr       Size     Offset objfile
            0x400000           0x401000     0x1000        0x0 /usr/local/jdk1.7.0_79/bin/jdb
            0x600000           0x601000     0x1000        0x0 /usr/local/jdk1.7.0_79/bin/jdb
           0x1669000          0x168a000    0x21000        0x0 [heap]
           ...
