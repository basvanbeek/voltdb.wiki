I just started working at VoltDB.  The wiki page for building with VoltDB seem to be
oriented to working with Linux.  I have a macbook, so I thought I would document the
kit for building on a mac as I figure it out.  This was all done on April 20, 2015, so
it may not be completely timely.

1. I installed Xcode.  I don't know if this is strictly necessary.  This process is slightly confusing.  You first need to log in to the Apple store with your Apple ID and install the Xcode application.  This is straightforward.  But then, the Apple store will tell you Xcode is installing even after it's finished installing.  You will need to start up the Xcode application in order to get the App store to tell you it's installed.  There doesn't seem to be any feedback to describe this.
1. I installed Apache Ant.  This seemed straightforward, as it's an ordinary java application.  However, it comes to you as a big filesystem tree in a tarball.  You need to untar it someplace.  I put it in $HOME/share/apache-ant-1.9.4, and put $HOME/share/apache-ant-1.9.4/bin on my shell's path.
1. I installed the Java7 JDK. I downloaded this from the Oracle web site.  Since Oracle is on the path to end-of-lifing Java7, you have to search around to get the latest Java7 JDK.  Apparently Java8 is not usable for us.
1. More later