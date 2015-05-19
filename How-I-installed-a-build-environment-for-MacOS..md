I just started working at VoltDB.  The wiki page for building with VoltDB seem to be
oriented to working with Linux.  I have a macbook, so I thought I would document the
kit for building on a mac as I figure it out.  This was all done on April 20, 2015, so
it may not be completely timely.  The difference is not all that great, but some tools
must be acquired from non-standard places.

Just for context, I started from the [Eclipse setup page](https://github.com/VoltDB/voltdb/wiki/Setting-up-an-Eclipse-Project) which is on the github wiki.

## Prerequisites for the Mac.
1. I installed Xcode.  
This gives you gcc and clang.  This process is slightly confusing.  You first need to log in to the Apple store with your Apple ID and install the Xcode application.  This is straightforward.  But then, the Apple store will tell you Xcode is installing even after it's finished installing.  You will need to start up the Xcode application in order to get the App store to tell you it's installed.  There doesn't seem to be any feedback to describe this.
1. I installed Apache Ant.  
This seemed straightforward, as it's an ordinary java application.  However, it comes to you as a big filesystem tree in a tarball.  You need to untar it someplace.  I put it in $HOME/share/apache-ant-1.9.4, and put $HOME/share/apache-ant-1.9.4/bin on my shell's path.
1. I installed the Java7 JDK.  
I downloaded this from the Oracle web site.  Since Oracle is on the path to end-of-lifing Java7, you have to search around to get the latest Java7 JDK.  Apparently Java8 is not usable for us.
1. I installed eclipse.  
I installed version 4.4.2, which is the latest version of Luna.  The eclipse set up wiki says to use 3.7, but that's outdated.
1. Follow the rest of the procedure.   
The rest of the procedure is pretty much the same as for Linux.

## More tools.
So, with eclipse seemingly hitting on all cylinders, I thought to try to add a couple of
other tools.  I'm especially interested in code understanding tools, since I am just
starting out with the VoltDB source codebase.  N.B. Some of this is not very conclusive.
This is more of a running comment on my progress.

### C++ Tools
1. Doxygen  
Doxygen is a tool to extract documentation from comments in source code.  It's similar
to javadoc, though it's different enough that it's its own executable.  There is a
mac installer.  You can find it [here](http://www.stack.nl/~dimitri/doxygen/index.html).
In the GUI, on the Project tab, there is a check-box labelled "Scan recursively".  If
you don't check this you will not get very interesting output.  Doxygen's C++ parser
is somewhat weak.  There is a way to use the Clang C++ parser, but I have not explored
it.
1. Eclipse CDT  
It's very possible that the Eclipse CDT is very useful for editing the VoltDB C++
code.  I have not started to figure this out.  Doxygen (c.f. above) does not
parse modern C++ very well.  If the source code had more Doxygen-enabled comments
it would help.  It's likely that Eclipse has better language processing capabilities.
1. Qt Creator  
I also tried Qt Creator.  I suspect it's very useful for C++.  But as I have found
out, working with VoltDB requires a lot of Java and C++ together.  So, I think it's
better to use an IDE which does both.### Java Tools
I don't have anything here.
