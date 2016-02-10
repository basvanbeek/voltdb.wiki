# What this gives you.
This gives you a way of using Eclipse on C++ code.  You get code indexing and
building.  It's possible to debug the EE using gdb or lldb,
but that is not detailed here.  This just helps you get your project building,
and helps you browse the code.

There used to be a complicated way to do this documented here.  But the solution
[here](http://www.codexperiments.com/java/2011/03/tips-tricks-an-hybrid-javac-eclipse-revisited/)
is much easier and works better.  This link gives the pattern used here for VoltDB.

1. Make sure the Java project is properly configured.  This should not take much work.
1. Use "File->New->Other->C/C++/Convert to a C/C++ Project".  This will add the C++
Nature to your Java project.  This is Eclipse terminology for making this a C++ project
as well as a Java project.
1. On the next form choose voltdb.
1. Choose "Makefile project" with the appropriate toolchain.  On the mac choose Mac GCC.
1. Click ok and you are done.

But you still need to tell Eclipse how to build.  This is slightly complicated, but not
all that complicated.

1. In the voltdb project properties, choose the C++ Build properties page.
1. Create two Configurations, one called Debug and one called Release.  Both should
be copies of the Default configuration, but delete the Default after you make Debug and
Release.
1. Under the Builder Settings tab, still in the C++ Build properties page, set the
build directories for each configuration.  This is ${workspace_loc:/voltdb/obj/debug}
for Debug and ${workspace_loc:/voltdb/obj/release} for the release configuration.
1. Under the Behavior tab, choose Enable Parallel Build and Use Optimal Jobs. You can do this
once for all configurations by choosing "All configurations" in the top combo box.
1. Under the Behavior tab, again, change the build target from "all" to "main".  Tick the
"Build on Resource Save" if you like, but this may be very busy.  Again, you can do this once
for all configurations.
1. There is nothing to set in the Refresh Policy page, though don't let that stop you from
looking at it.

Now, the C++ and Java indexers will both work seamlessly.  If you want to build C++ through
the GUI you can change to a C++ perspective and mash the little hammer.

## How to debug C++ code in Eclipse on the Mac.
  This is really pretty easy.  It should not be this hard, but Apple really does
  not want to make it easy to use non-Apple tools  The instructions for getting
  gdb and making it usable can be found on this web page:
      http://wiki.lazarus.freepascal.org/GDB_on_OS_X_Mavericks_and_Xcode_5
  Search for "macos gdb xcode 5" if this address does not work.  Mostly you just
  have to install homebrew if necessary, install gdb and sign the gdb binary.

  After you have acquired gdb and codesigned it, it will be in /usr/local/bin/gdb.
  Go to the Eclipse preference page, choose C/C++ -> Debug -> GDB and set the
  location of the GDB Debugger to /usr/local/bin/gdb, or wherever you want it
  to be.
     
  GDB seems to be able to debug clang++ binaries, so you should be all set.  You can
  debug VoltDB unit tests as C++ applications.  Presumably you can attach to VoltDB
  servers running in IPC mode, but I have not tried that.  Attaching gdb to a VoltDB
  server running in a JVM would probably not work very well.  But no crockery would
  be broken, so try it and see.




	   