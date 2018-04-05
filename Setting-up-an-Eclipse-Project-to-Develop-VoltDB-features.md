### Note:
This is for setting up a project for VoltDB employees or contributors to develop the database itself.  If you want to set up a project for developing an application that uses VoltDB, follow [these instructions](https://github.com/VoltDB/voltdb/blob/master/examples/HOWTOs/EclipseUnitTestDebug.md).

### Assumptions

* You are running a version of Linux or OS X that can build and run VoltDB. 
* You have installed all of the prerequisite software to build VoltDB.
* You have, in fact, built VoltDB using the command line. 

All of the above are described [here](https://github.com/VoltDB/voltdb/wiki/Building-VoltDB).

* You have installed Eclipse, either via a download from [eclipse.org](http://eclipse.org/downloads), or via your distribution's package manager. We recommend Eclipse Indigo 4.4.x or later.  Some Linux distributions will package an older version which may or may not work, but upgrading is easy.
* You are running recent code from the master branch. If not, your mileage may vary.

### 1. Create or choose an Eclipse workspace directory

You may already be using Eclipse and have a workspace directory you want to use. If you don't have a workspace, or you would like to use a new workspace, create a folder somewhere to be your Eclipse workspace. For the purposes of this walkthrough, assume you're making a folder called `workspace` in your home directory, like so:

```
    mkdir ~/workspace
```

At a command prompt, make the workspace directory your working directory.

```
    cd ~/workspace
```

### 2. Put the VoltDB source in the workspace directory and build it.

You may already have a working copy of the VoltDB source somewhere. In that case, you can move (or copy) it to the workspace directory. Assuming my existing checkout is at `~/projects/voltdb` and my working directory is `~/workspace`:

```
    mv -rf ~/projects/voltdb
    cd voltdb
```

Alternatively, you can clone the VoltDB source repository into your workspace and build it:

```
    git clone https://github.com/VoltDB/voltdb.git
    cd voltdb
    ant
```

If that's unsuccessful, see the [[Building VoltDB]] page for more details.

### 3. Setting up the Eclipse project template

Make sure your working directory is still the voltdb working copy directory inside your workspace folder. 

VoltDB provides a template Eclipse `.classpath` file called `template.classpath`. The Eclipse `.classpath` file acts as a project manifest, describing where the source files and jar files are and where the built files go. To use the template, copy it like so:

```
   cp template.classpath .classpath
```

It's best to copy, rather than to rename because `template.classpath` is a git-tracked file and git might complain if it's missing.

### 4. Start Eclipse and set the workspace

Now fire up Eclipse however you want. You'll need to make sure it's using the right workspace. 

* If you've used this Eclipse installation before, already have a workspace (that now contains VoltDB source), and want to use that workspace, you should be all set.
* If you've never launched Eclipse before, it will ask you to pick a workspace in a dialog box. Enter the right path and continue.
* If you've used this Eclipse installation before, but want to change the workspace, there is a "Switch Workspace" command in the "File" menu. Select it and set the new path appropriately.

If you haven't run Eclipse before, you may have to click through a splash screen to get to the main screen. If you see the splash screen with circular buttons and no labels, note that the labels display as tooltips on mouseover. Click the button to take you to the workspace.

### 5. Create the Project

From the "File" menu, select "New" followed by "Java Project". You'll need to name this project "voltdb" to match the name of the workspace subfolder that contains your VoltDB source code. 

If you've done this part right, most of the options on the first screen will be grayed out. Everything needed to set up the project is pulled from the ".classpath" file, so you won't need to make any changes. 

There are some specific JVM settings needed to successfully build VoltDB, and these must be set at the JRE level.  Since these settings include VoltDB-specific arguments, we recommend creating a project-specific JRE.  

Click "Configure JREs".  Select "Java SE 8 [1.8.0_version]", then click "Duplicate".  Then on the JRE Definition dialog, make the following changes:

For the JRE name, add a suffix to the JRE name such as "(for VoltDB)".

For "Default VM Arguments:", add the following:

    -ea -Xmx1g -Duse.javalib=true -Dlog4j.configuration=file:${workspace_loc:voltdb/tests}/log4j-allconsole.xml

Then click "Finish".

Back on the "Create a Java Project" dialog, select "Use a project specific JRE" and select the duplicate JRE that you just created "Java SE 8 [1.8.0_version] (for VoltDB)".   

You can click "Finish", or to see what settings were used from the ".classpath" file, you can click "Continue" and then "Finish".

If all has gone well, your project will start building in the background. Once that is complete you will get a successful build with no errors (you will see Java compiler warnings, but those are expected). If you do see errors, skip ahead to the "When things go wrong" section below (apologies if there's no content there yet).

#### About those JVM arguments...

* `-ea`: This enables assertions. This has a trivial impact on performance, and it will often alert you to problems sooner and with more clarity.
* `-Xmx1g`: This sets the max heap to 1GB. This is plenty large for almost any use of VoltDB. For most use cases, 256MB would be enough, but if you have 8GB of system memory or more, a 1GB max heap is a safer choice.
* `-Dlog4j.configuration=file:${workspace_loc:voltdb/tests}/log4j-allconsole.xml`: This provides a sensible configuration to [log4j](http://logging.apache.org/log4j/), our primary logging library. If you don't pass this property to the JVM, you will see very little output from VoltDB. Note that your path to the config file will be slightly different (particularly, it will contain your own username). Make sure you prefix the path with "file:" to make it a URI. Note that absolute paths will have a 3rd slash to denote the root directory. The example above uses a relative path off of the ${workspace_loc} variable. Change "voltdb" to reflect your project name, if different.
* `-Duse.javalib=true`: This will ensure that VoltDB server will be able to load the JNI library in Eclipse environment as well. VoltDB server loads the library by default from server jar, which is not available when running in Eclipse. This flag will override loading from the jar and will use java.library.path instead.

We at VoltDB know two places to set args for the JVM used when running code inside Eclipse. You can either set workspace-global options for all code run, or local options for a particular JUnit test case or main() routine. It would be nice if you could configure something project-global so that, for instance, it affected only VoltDB executables but not other projects in your workspace. If anyone knows how this might be accomplished, let us know.

Setting JVM configuration for a JRE is preferred. That way you don't have to retype the settings all the time, and you're less likely to forget to enable assertions or logging for an individual test. If you already created a project using your default JRE, you can still do this, first choose the "Preferences" menu item. This item is in the "Eclipse" menu on the Mac and in the "Window" menu on Linux (usually). From the hierarchical menu on the left, choose "Java" and then the sub-item, "Installed JREs". There should now be one or more JVMs listed on the right; one should be a default. 

To change the settings for a JRE, select it, and click "Edit...". A new dialog box will appear. Now you can add command line arguments to "Default VM Arguments:".  You could do this for your default JRE, but since these settings are specific to VoltDB, you might prefer to create a project-specific JRE as described above.

The other option is to set this same configuration for individual JUnit test cases or main() routines. To do this, select the "Properties" menu item from the "Project" menu. From the hierarchical menu on the left, choose "Run/Debug Settings". If you have never run any code in Eclipse, you may not have any launch configurations. Come back to this point after you have either run some code with the default settings, or created a launch configuration with the "New..." button. Once you have launch configurations, select one and click the "Edit..." button.

The dialog that appears is tabbed at the top below the "Name:" field. Select the second tab named "Arguments". In the "VM arguments box in the middle, enter the same content from above:

    -ea -Xmx1g -Duse.javalib=true -Dlog4j.configuration=file:${workspace_loc:voltdb/tests}/log4j-allconsole.xml

Then click "OK". Your test or main() routine will now run with assertions, heap and logging set correctly. Note that you will need to make this setting change for each launch configuration. Since this rapidly becomes annoying, most people set these options globally.

### 7. VoltDB Coding Conventions and Eclipse Save Actions

VoltDB has several coding conventions that are enforced during the building process. Specifically, you must remove all trailing spaces at the end of a line, and even on blank (empty) lines. Code convention information [here](https://github.com/VoltDB/voltdb/wiki/Code-conventions-&-licensing). Prior to checking in code, you should run "ant licensecheck" and it will verify that your code doesn't have trailing whitespaces. If you are an Eclipse user, which I assume you are since you are reading this chapter, you can set up a default "Save Action" to "Remove trailing white spaces on all lines".  

If you create a default Save Action, VoltDB recommends creating the action with the following settings:

* Open  project Properties->Java->Editor->Save Actions.
* Select "Perform the selected actions on save"
* Select "Organize imports"
* Select "Additional actions", and then choose "Configure..."
* Configure: "Remove unused imports"
* Configure: "Add missing @Override annotations"
* Configure: "Add missing @Override annotations to implementations of interface methods"
* Configure: "Add missing @Deprecated annotations"
* Configure: "Remove trailing white spaces on all lines"

Note that if your save action reformats the source code considerably, please apply the reformatting first, check it into git, then apply your changes.  This will highlight a concise change/diff set for your changes.

Additionally, a rule of thumb when editing VoltDB code:  Do not introduce new code formatting - follow the current formatting conventions already in use in the code you are editing, or migrate it to the following:

```java
class Foo implements PureAwesome
{
    public void kickAss()
    {
        if (takeNames) {
        }
        else {
        }
    }
}
```

### 8. Running VoltDB from within Eclipse

If you want to run/debug VoltDB database from within Eclipse, follow the steps below:
1. Go to "Run -> Debug Configurations" or "Run -> Run Configurations";
2. Right-click the "Java Application" tree item from the left, choose "New";
3. In the "Main" tab, give a name to the configuration, say "voltdb community";
4. In the "Project" text box, type in "voltdb" if running community edition, "pro" if running enterprise edition;
5. In the "Main class" text box, type in "org.voltdb.VoltDB";
6. Switch to the "Arguments" tab, enter the arguments for different running scenarios:
    * If you are running `voltdb init --force`, type in `initialize force voltdbroot "${workspace_loc}/voltdb"`;
    * If you are running VoltDB community edition, type in `voltdbroot "${workspace_loc}/voltdb" probe placementgroup 0 mesh`
    * If you are running VoltDB community edition but in the IPC mode, type in `voltdbroot "${workspace_loc}/voltdb" ipc probe placementgroup 0 mesh`
    * If you are running VoltDB enterprise edition, type in `license "${workspace_loc}/voltdb/voltdb/license.xml" voltdbroot "${workspace_loc}/voltdb" probe placementgroup 0 mesh`, assuming that you have placed the license file in the default location.
    * If you want to run a VoltDB node in Eclipse as a part of a local cluster, you need to specify explicitly the port numbers so that it doesn't conflict with other nodes you started locally. Here is a script that calculates the ports:
```bash
veclipse() {
    if [ $# -ne 2 ]; then
        echo "${FUNCNAME[0]} [host count] [node ID]: Get the command to start the [node ID]-th node in a [host count]-node cluster in Eclipse."
        return
    fi
    local port=$(echo "21212+$2-1" | bc)
    local adminport=$(echo "21212-$2+1" | bc)
    local httpport=$(echo "8080+$2-1" | bc)
    local internalport=$(echo "3021+$2-1" | bc)
    local zkport=$(echo "7181+$2-1" | bc)
    local ports="port $port adminport $adminport httpport $httpport internalport $internalport zkport $zkport"
    echo "To run in Eclipse, use:"
    echo "license \"\${workspace_loc}/voltdb/voltdb/license.xml\" voltdbroot \"\${workspace_loc}/voltdb/node$2\" probe placementgroup 0 $ports mesh localhost hostcount $1"
}
```
This is based on the assumption that you already initialized the `voltdbroot` folder under `${workspace_loc}/voltdb/node${node id}`.
For example, I want to start a 3-node cluster locally, with site-per-host=2, k=2, I need to prepare the following deployment.xml:
```xml
<deployment>
    <cluster hostcount="3" sitesperhost="2" kfactor="2" />
</deployment>
```
Then in the `voltdb` folder, I need to initialize the `voltdbroot` folders like:
```
voltdb init --force -D node1 -C deployment.xml
voltdb init --force -D node2 -C deployment.xml
voltdb init --force -D node3 -C deployment.xml
```
Assume I want to start node1 and node3 in command line, but start node2 in Eclipse to debug, I will need to run in command-line:
```
voltdb start -c 3 -H localhost:3021 -D node1 \
             --admin=21211 --client=21212 --http=8080 --internal=3021 --zookeeper=7181 &
voltdb start -c 3 -H localhost:3021 -D node3 \
             --admin=21209 --client=21214 --http=8082 --internal=3023 --zookeeper=7183 &
```
In Eclipse, start `org.voltdb.VoltDB` with the following arguments that you can also get from the bash script I provided above:
```
license "${workspace_loc}/voltdb/voltdb/license.xml" voltdbroot "${workspace_loc}/voltdb/node2" probe placementgroup 0 port 21213 adminport 21211 httpport 8081 internalport 3022 zkport 7182 mesh localhost hostcount 3
```

7. Save the configuration and now you can run/debug VoltDB in Eclipse.

### 9. Running a JUnit test case from within Eclipse

There is nothing unique to VoltDB about running JUnit tests from within Eclipse. There's lots of documentation out there and your search engine of choice will be good to you.

To verify that you've got everything working up to this point, it's probably smart to try running at least one test.

At the main Eclipse window, with the "Package Explorer" tab open (usually on the left), expand the package under "tests/frontend" called "org.voltdb". Right-click on the file named "TestAdHocQueries.java". Choose "Run As..." and then "JUnit Test".

The test should run and the "JUnit" tab in Eclipse should have a nice green bar showing all tests passed.

### 10. When things go wrong

This section lists some common problems and their solutions, but will continue to get fleshed out a bit. Feedback on this section is welcome.

#### You haven't built VoltDB properly on the command line

Eclipse will only build Java code from source. It won't build C++ code and it won't custom build steps that generate code. Code for our system catalogs and code for some of our log messages are generated by scripts run by `ant` on the command line. If you have never run `ant` on a working copy, an Eclipse project won't compile. Furthermore, if you have never run `ant` to build the native binaries, you won't be able to run any VoltDB code that starts a server from within Eclipse. See the [[Building VoltDB]] section for help on command line building.

Note that if you pull changes that affect the C++ code, or if you switch to a branch with different C++ code, you'll want to do a clean build on the command line before digging in with Eclipse:

    ant clean default

#### Project 'voltdb' is missing required library: ...

This error indicates that the Eclipse project's ".classpath" file it out of date.
The Eclipse ".classpath" file lists all of the Java jar files, src directories and JVMs the project needs. 

Take a not so hypothetical example where a VoltDB engineer has upgraded VoltDB's embedded HTTP server Jetty. Jetty has 5 jars in the /lib directory, each with a version number in the filename. If they get updated, hopefully the engineer who updated them also updated the "template.classpath" file. 

Still, your personal ".classpath" folder won't be changed, as it's not part of the repository. When you pull the change, you'll notice an exclamation point error over the project's icon in the Package Explorer in Eclipse. There are two ways to fix this. The easy way is to simply re-copy the "template.classpath" over your ".classpath" again. The second option is to use Eclipse's "Java Build Path" GUI editor. With the project root highlighted in the "Package Explorer", open the "File" menu and select "Properties". From the "Properties" dialog box, choose "Java Build Path" from the hierarchical menu on the left. This brings up a tabbed editor on the left where you can add source folders, Java jars and JVM settings.

To use this dialog to fix the specific Jetty upgrade problem, select the "Libraries" tab. Find the 5 missing jars in the list and use the "Remove" button to get rid of them. Then click the "Add JARs" button and navigate to the "lib" directory inside your project. There are lots of jars in this folder, but those that are already included in the project will be hidden. You should only see the five new Jetty jars, so add those and the errors will go away.

Another problem that might arise is that a VoltDB engineer might add a new jar and start using it. This can be fixed the exact same two ways, but it will manifest itself as regular Java errors, rather than missing jar reference errors (red Xs, not !s). The errors will be wherever a class from the new jar is used in the source. Please contact us at VoltDB if you experience any error like this that is not fixed by re-copying the `template.classpath` file.
