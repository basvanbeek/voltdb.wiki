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

If you want to install the stuff we (VoltDB Engineers) do, then run one of these commands:

For Centos 5.x, first install [EPEL](http://fedoraproject.org/wiki/EPEL) to get new Python, then packages:

    wget http://download.fedoraproject.org/pub/epel/5/i386/epel-release-5-4.noarch.rpm
    sudo rpm -Uvh epel*.rpm
    sudo yum -y install ant ant-nodeps ant-junit ant-scripts ant-javadoc \
        ant-trax gcc gcc-c++ python valgrind ntp python26 git-all python26-httplib2 \
        python26-distribute python26-devel ccache

For Centos 6.x, first install [EPEL](http://fedoraproject.org/wiki/EPEL) to get some newer stuff, then packages:

    wget http://download.fedoraproject.org/pub/epel/6/i386/epel-release-6-5.noarch.rpm
    sudo rpm -Uvh epel*.rpm
    sudo yum -y install ant ant-nodeps ant-junit ant-scripts ant-javadoc ant-trax \
        gcc gcc-c++ python valgrind ntp python26 git-all python-httplib2 \
        python-setuptools python-devel ccache

For Recent Ubuntus:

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