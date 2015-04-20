I just started working at VoltDB.  The wiki page for building with VoltDB seem to be
oriented to working with Linux.  I have a macbook, so I thought I would document the
kit for building on a mac as I figure it out.  This was all done on April 20, 2015, so
it may not be completely timely.  The difference is not all that great, but some tools
must be acquired from non-standard places.

Just for context, I started from the original [New Developer's page](https://wiki.voltdb.com/pages/viewpage.action?pageId=557091#NewDeveloperIntro-%28akaNewDeveloperIntro%29-GettingAccounts&PermissionsSetUpEverywhere).  This led me to the [Eclipse setup page](https://github.com/VoltDB/voltdb/wiki/Setting-up-an-Eclipse-Project) which is on the github wiki.

1. I installed Xcode.  
This gives you gcc and clang.  This process is slightly confusing.  You first need to log in to the Apple store with your Apple ID and install the Xcode application.  This is straightforward.  But then, the Apple store will tell you Xcode is installing even after it's finished installing.  You will need to start up the Xcode application in order to get the App store to tell you it's installed.  There doesn't seem to be any feedback to describe this.
1. I installed Apache Ant.  
This seemed straightforward, as it's an ordinary java application.  However, it comes to you as a big filesystem tree in a tarball.  You need to untar it someplace.  I put it in $HOME/share/apache-ant-1.9.4, and put $HOME/share/apache-ant-1.9.4/bin on my shell's path.
1. I installed the Java7 JDK.  
I downloaded this from the Oracle web site.  Since Oracle is on the path to end-of-lifing Java7, you have to search around to get the latest Java7 JDK.  Apparently Java8 is not usable for us.
1. I cloned the voltdb public repository.  
This is essentially the same as the build page on the wiki.  Be sure to build the project from the command line before you start up eclipse.
1. I installed eclipse.  
I installed version 4.4.2, which is the latest version of Luna.  The eclipse set up wiki says to use 3.7, but that's outdated.
1. Follow the rest of the procedure.   
The rest of the procedure is pretty much the same as for Linux.
