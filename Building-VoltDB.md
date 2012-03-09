_The following is skeleton documentation in the process of being expanded._

## Setting up your environment

VoltDB's code and build system is setup to run on 64-bit Linux or OS X running on X86_64. We've built on linux kernels from 2.6.18 and up. We test OS X builds on 10.6 and 10.7, but the basic build may still work on 10.5.

In addition, VoltDB's build system requires the following software:

* Java 1.6 or 1.7
* Apache [Ant](http://ant.apache.org/) 1.7 or newer
* GNU C++ 4.2 or newer or many versions of GCC/Clang
* [Python](http://python.org) 2.4 or newer

Parts of our test code requires [Valgrind](http://valgrind.org/) on Linux (but not OS X).

There are other tools that are not required, but are quite useful, like [ccache](http://ccache.samba.org/).

## Getting the code

    git clone https://github.com/VoltDB/voltdb.git

## Building

    cd voltdb
    ant

## Running Unit Tests

Our primary test target is `ant check`, which runs all of the basic unit tests of the C++ code, the Java code and the distribution building process. A warning: it takes over an hour on fast quad-core desktops. Some tests may not pass on slower machines or machines with less than 8gb of ram. These are known issues being currently addressed.