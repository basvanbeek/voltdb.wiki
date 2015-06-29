## Setting up your environment

VoltDB's code and build system is setup to run on 64-bit Linux or OS X running on X86_64. We've built on Linux kernels from 2.6.18 and up. We test OS X builds on 10.8 and 10.10, but the basic build may still work on older other OS X versions.

In addition, VoltDB's build system requires the following software:

* Java 1.7 (Note: No building on Java 1.8 yet)
* Apache [Ant](http://ant.apache.org/) 1.7 or newer
* GNU C++ 4.2 or newer or many versions of GCC/Clang
* [Python](http://python.org) 2.6 or newer (probably works on 2.4 for now)

Parts of our test code requires [Valgrind](http://valgrind.org/) on Linux (but not OS X).

There are other tools that are not required, but are quite useful, like [ccache](http://ccache.samba.org/).

If you want to install the stuff we (VoltDB Engineers) do, then run one of these commands:

#### For Centos 6.x, first install [EPEL](http://fedoraproject.org/wiki/EPEL) to get some newer stuff, then packages:

    wget http://download.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm
    sudo rpm -Uvh epel*.rpm
    sudo yum -y install ant ant-nodeps ant-junit ant-scripts ant-javadoc ant-trax \
        gcc gcc-c++ python valgrind ntp python26 git-all python-httplib2 \
        python-setuptools python-devel ccache

Note by John Hugg on 6/29/15: I'm not sure you still need EPEL on CentOS to build VoltDB on CentOS 6 or 7. If you're picking a Linux OS to do VoltDB work, most of us use Ubuntu variants and the going might be a bit easier.

#### For Recent Ubuntus (We test on 12.04, 14.04):

    sudo apt-get -y install ant build-essential ant-optional default-jdk python \
        valgrind ntp ccache git-arch git-completion git-core git-svn git-doc \
        git-email python-httplib2 python-setuptools python-dev apt-show-versions

## Getting the code

    git clone https://github.com/VoltDB/voltdb.git

## Building

    cd voltdb
    ant

To do a clean build, run `ant clean`. It's a good idea to do a clean build if you switch branches or if you remove code. Once catch with Java is that if you remove a source file (especially a JUnit test), the compiled class file is not automatically removed from the classpath used for later runs. A clean build will fix this.

## Running Unit Tests

Our primary test target is `ant check`, which runs all of the basic unit tests of the C++ code, the Java code and the distribution building process. A warning: it takes over an hour on fast quad-core desktops. Some tests may not pass on slower machines or machines with less than 8gb of ram. These are known issues being currently addressed.

To run just the JUnit tests, try `ant junit`. Note, this won't re-build, so `ant && ant junit` might work better.

To run just the Execution Engine tests (C++), run `ant eecheck`.

To run an individual JUnit test case like _org.voltdb.TestParameterSet_, try `ant junitclass -Djunitclass=TestParameterSet`.

To learn about additional Ant tasks, try `ant -p`. Feel free to ask questions as well.