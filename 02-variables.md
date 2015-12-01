View the [source code](/Steve53/examples-java/blob/master/02-variables/Variables.java).

Compile and run:

    javac Variables.java
    java Variables

Compile and run under the debugger:

    javac -g Variables.java
    jdb Variables

Demonstrates declaring variables and printing their values.

Debugging

    jdb Variables

In another terminal:

    sudo apt-get gdb

    ps -C jdb
    PID TTY          TIME CMD
    11370 pts/0    00:00:00 jdb

    sudo gdb -p 11370

