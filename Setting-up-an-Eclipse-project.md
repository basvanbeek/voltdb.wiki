### Assumptions

* You are running a version of Linux or OS X that can build and run VoltDB.
* You have installed all of the perquisite software to build VoltDB.
* You have, in fact, built VoltDB using the command line, as described [[here|Building VoltDB]].
* You have installed Eclipse, either via a download from [eclipse.org](http://eclipse.org), or via your distribution's package manager. Note that the current version of Eclipse at the time of this writing is 3.7 and many distributions will package an older version. Downloading is pretty painless as the install has no real dependencies. 

### 1. Create or choose an Eclipse workspace directory

You may already be using Eclipse and have a workspace directory you want to use. If you don't have a workspace, or you would like to use a new workspace, create a folder somewhere to be your Eclipse workspace. For the purposes of this walkthrough, assume you're making a folder called `workspace` in your home directory, like so:

`mkdir ~/workspace`
    

At a command prompt, make the workspace directory your working directory.

`cd ~/workspace`

### 2. Put the VoltDB source in the workspace directory and build it.

You may already have a working copy of the VoltDB source somewhere. In that case, you can move (or copy) it to the workspace directory. Assuming my existing checkout is at `~/projects/VoltDB` and my working directory is `~/workspace`:

`mv -rf ~/projects/VoltDB .`

Alternatively, you can clone the VoltDB source repository into the workspace. Assuming your working directory is `~/workspace`:

`git clone https://github.com/VoltDB/voltdb.git`

Now you need to make sure the native binaries are built and in the right places by building VoltDB.

    cd VoltDB
    ant

If that's successful, then we can move on. If not see the [[Building VoltDB]] page for more details.

### 3. Setting up the Eclipse project template

Make sure your working directory is still the VoltDB working copy directory inside your workspace folder. 

VoltDB provides a template Eclipse `.classpath` file called `template.classpath`. The Eclipse `.classpath` file acts as a project manifest, describing where the source files, jar files are and where the built files go. To use the template, copy it like so:

`cp template.classpath .classpath`

It's best to copy, rather than to rename because `template.classpath` is a git-tracked file and git might complain if it's missing.

### 4. Start Eclipse and set the workspace

Now fire up Eclipse however you want. You'll need to make sure it's using the right workspace. 

* If you've used this Eclipse install before, already have a workspace (that now contains VoltDB source), and want to use that workspace, you should be all set.
* If you've never launched Eclipse before, it will ask you to pick a workspace in a dialog box. Enter the right path and continue.
* If you've used this Eclipse install before, but want to change the workspace, there is a "Switch Workspace" command in the "File" menu. Select it and set the new path appropriately.

If you haven't run Eclipse before you may have to click through a splash screen to get to the main screen. If you see the splash screen with circular buttons and no labels, note that the labels display as tooltips on mouseover. Click the button to take you to the workspace.

### 5. Create the Project

_Coming soon_

### 6. Set Global JVM Defaults

_Coming soon_