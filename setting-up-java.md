Download jdk-7u79-linux-x64.tar.gz from
[here](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html).

    gcloud compute copy-files ./jdk-7u79-linux-x64.tar.gz stevepe@maven-test-5:~

    sudo -s
    tar xf -C /usr/local

In ~/.bashrc:

    export JAVA_HOME=/usr/local/jdk1.7.0_79
    export PATH=/usr/local/jdk1.7.0_79/bin:$PATH

Then: 

    source ~/.bashrc

Verify that java and javac are installed and on your path:

    java -version
    java version "1.7.0_79"
    Java(TM) SE Runtime Environment (build 1.7.0_79-b15)
    Java HotSpot(TM) 64-Bit Server VM (build 24.79-b02, mixed mode)

    javac -version
    javac 1.7.0_79

### Java Debugger

[jdb - The Java Debugger](https://docs.oracle.com/javase/7/docs/technotes/tools/windows/jdb.html)

[Debugging with jdb](http://www.javaworld.com/article/2077445/testing-debugging/debug-with-jdb.html)

To debug, compile with the -g flag.

### gdb

    sudo apt-get gdb

    ps -C jdb
    PID TTY          TIME CMD
    11370 pts/0    00:00:00 jdb

    sudo gdb -p 11370
