This page describes how can you debug the VoltDB execution engine code with LLDB on OS X. I tested all of this on OS X 10.12.4.

## Install LLDB
To install LLDB on your Mac, just install the latest version of [XCode](https://itunes.apple.com/us/app/xcode/id497799835?ls=1&mt=12).

After the installation, just type `lldb` in Terminal to verify if it works:
```
$ lldb
(lldb) 
```

## Steps to attach LLDB to your running VoltDB database
First, start a VoltDB database following the instructions [here](https://docs.voltdb.com/UsingVoltDB/ChapStartDB.php). Basically, you need to run:
```
$ voltdb init
$ voltdb start &
```
Then we need to know the process ID of the running VoltDB. The normal way I used to do this is using the `ps` command.
For example:
```bash
$ ps aux | grep org.voltdb.VoltDB | grep -v grep | tr -s ' ' | cut -f2 -d' '
24576
```
Now we know the process ID, we can launch LLDB and attach it to the VoltDB process (replace 24576 with your actual process ID):
```
$ lldb -p 24576
(lldb) process attach --pid 24576
Process 24576 stopped
* thread #1, queue = 'com.apple.main-thread', stop reason = signal SIGSTOP
    frame #0: 0x00007fffce53b34a libsystem_kernel.dylib`mach_msg_trap + 10
libsystem_kernel.dylib`mach_msg_trap:
->  0x7fffce53b34a <+10>: retq   
    0x7fffce53b34b <+11>: nop    

libsystem_kernel.dylib`mach_msg_overwrite_trap:
    0x7fffce53b34c <+0>:  movq   %rcx, %r10
    0x7fffce53b34f <+3>:  movl   $0x1000020, %eax          ; imm = 0x1000020 

Executable module set to "/Library/Java/JavaVirtualMachines/jdk1.8.0_92.jdk/Contents/Home/bin/java".
Architecture set to: x86_64h-apple-macosx.
(lldb) 
```
You, of course, can manually type `process attach --pid 24576` after launching LLDB.
Sometimes the debugging process is interrupted by some SIGBUS signals. You can disable it by typing:
```
pro hand -s false -n false SIGBUS
```

Another common interruption is the "EXC_BAD_ACCESS" exception. Currently, there is no option in LLDB to turn this off. But I have a forked LLDB [repo](https://github.com/yzhang1991/lldb) where I fixed this issue by making a small change in the code. If you keep getting the "EXC_BAD_ACCESS" exception while you are debugging, you can check out this repo and build LLDB from source. The building instruction for OS X can be found [here](https://lldb.llvm.org/build.html#BuildingLldbOnMacOSX).

The usage of LLDB is kind of similar to GDB, if you do not know how to use it, here is a [tutorial](https://lldb.llvm.org/tutorial.html) for you.