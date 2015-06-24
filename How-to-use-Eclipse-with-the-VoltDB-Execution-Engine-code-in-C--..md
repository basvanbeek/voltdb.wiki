# What this gives you.
This gives you a way of using Eclipse on C++ code.  You get code indexing
and some kinds of debugging.  You will not be able to debug the C++ code in
a running server using JNI.  You will be able to debug C++ code in a running
server using IPC.

I've described two ways to do this.  The old way is the way I used to do it,
and is here for hyterical porpoises.  The new way is what I'm using now.  The
two ways are almost equivalent, but the new way gives you access to the git
project.

There are a lot of steps, but it goes pretty quickly.  You probably only need
to do this once.  The project setup should be the same when you switch git branches.
That's been my experience, but I won't pretend to have met all the edge cases.

## The old way.
  1. Make a new C++ project following these steps:
     1. File -> New -> Other -> C/C++ -> Makefile Project with Existing Code.
     2. Configure its name and code location.
        1. Call it anything you want, say voltdb_ee.
        2. Make its code location be "${workspace_loc}/voltdb/src/ee".
        3. Choose C and C++ both.  I don't know what happens if you choose
  	 only C++.
        4. Choose the right toolchain.  On the Mac choose MacOSX GCC.
        5. Choose Finish to create the project.
     3. Configure the project further for building with the project preferences.
        These are on the context menu you get by right clicking on the project
        in the Project Explorer view, or else in the Project menu.
        1. On the C/C++ Build view.
  	 1. Make two configurations with the Manage Configurations button.
  	    Call these "debug" and "release".  Case matters.  Delete the
  	    existing "Default" configuration, as you will no longer need it.
  	    But don't delete it until you have created the others, as it's used
  	    as a template.
  	 2. Under "Builder Settings", make the build directory for each configuration
              be the string: "${workspace_loc}/obj/conf", where conf is "debug" or
              "release".  Eclipse will expand the variable ${workspace_loc}.  Do this for
  	    each configuration.
  	 3. Under "Behavior" untick the "Clean" radio button, and make the
  	    incremental build target be "main".  Do this for each target.
  2. Make a new project for the tests similarly.
     1. File -> New -> Other -> C/C++ -> Makefile Project with Existing Code.
     2. Configure its name and location.
        1. Use voltdb_eetest for the name, and make its code location be
  	 "${workspace_loc}/voltdb/tests/ee".
        2. Choose the toolchain, C and C++ both and Finish.
     3. Configure the project builds.
        1. One the C/C++ Build view:
  	 1. Make two configurations as before, debug and release.
  	 2. Configure Builder Settings as before.
  	 3. Under "Behavior" until the "Clean" radio button and make the
  	    incremental build target be "test".  Do this for each configuration.

## The new way.
  Here we will create one new project, which is located in the file system
  under the voltdb community project, but which links to folders
  in the voltdb project.  These links are Eclipse links only, and are
  not in the file system at all.  The project folder is in the the file
  system, but is not committed in git.
  1. Build voltdb in both debug and release modes, using ant.  Don't do
     "ant clean" during the builds.  This is just to get the folder
     with the output, which is used as a build directory.
     1. cd $WORKSPACE/voltdb
     2. ant clean              # To get a clean start.
     3. unset VOLTCORE VOLTPRO # To not cloud the issue with voltpro.
     4. ant -Dbuild=debug -Djmemcheck=NO_MEMCHECK default
     5. ant -Dbuild=release -Djmemcheck=NO_MEMCHECK default
  2. Create a new empty C++ project say, voltdb_ee.  The
     name is not all that important.  Do this with "File -> New -> Other -> C/C++ Project"
     and then choose "Makefile Project -> Empty Project" in the dialog box.
     Don't choose the default location.  Choose the location to be a
     folder inside $WORKSPACE/voltdb.  Eclipse complains if this folder
     exists, as it wants to create it itself.
  3. Configure the project properties.
     1. In "C/C++ General -> Paths and Symbols -> Source Location", select
	the "Link Folder" button, tick the "Link to folder in the file system"
	selection and browse to $WORKSPACE/voltdb/src/ee.  Make this folder's
	name be "src".
     2. Do this same thing a second time, but choose $WORKSPACE/voltdb/tests/ee,
	and call it "tests".
     3. Right click on the project in the Project Explorer, and choose
	"New -> Folder".  Not a source folder, just an ordinary folder this
	time.  In the dialog choose "Advanced -> Link to alternate location"
	and browse to $WORKSPACE/voltdb/obj.
     4. At this point you should have 3 folders in your new project, each with
        a link symbol.  The project should have a git branch displayed
        prominently to the right of the project name in the Project Explorer.
     5. Configure the builds in the Project Properties page.
	1. Choose C/C++ Build.
	2. Create two new configurations, Release and Debug.  Delete the old
	   Default configuration, but only after you create the Release and
	   Debug configs.
	3. In the "Builder Settings" tab, for each configuration choose the
	   default build command (make) and make the build directory
	   ${workspace_loc:/voltdb/obj/CONFIG}, where "CONFIG" is either
           release or debug, depending on the configuration.  You can
           choose this quickly with the "Workspace..." button to choose
           the folder.
	4. In the "Behavior" setting, make the Incremental Build Target
	   be "main test".  That's two targets.  If you want to select
	   the "Build on resource save", select "main" as well.  I find
	   this is too busy for me.  If you select "main test" all the tests
	   will be built every time you change a file, which is annoying.
	5. In the "Refresh Policy" tab, select voltdb_ee.  It will probably
	   be there already, so nothing needs to be done.
	6. Select Apply and OK to save things.
  4. Now the little hammer will build only the files which need to be built, depending
     what files you have changed.  Furthermore, all the git operations are available
     in your project.  You should be able to compare with older versions, inspect
     the history and use the Git Staging view to stage and commit C++ files.  Finally,
     the Eclipse C++ indexer should work pretty well.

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




	   
