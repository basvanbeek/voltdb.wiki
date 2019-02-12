# Configure CLion to create the voltdb project
* Clone VoltDB repository;
* Build VoltDB locally before loading the project into CLion (because the source files for the catalog needs to be generated).
* At the startup page, choose "Import Project From Sources";
* Locate the cloned repository, you will see a prompt says "Directory voltdb contains CMakeLists.txt", choose "Open Project"
* Open the CLion preference. On OS X, you can find the "Preference" menu item from the Application menu.
* In CLion preference, go to "Build, Execution, Deployment", find "CMake".
* In the Debug profile, set "Generation path" to "obj/debug" (or "obj/release" if in previous step you did release build).
* Click "Run -> Build", build the project.
* CLion may already build it once into "cmake-build-debug" folder, you can manually delete it so that it won't show up in your git status.

# Debug the execution engine using CLion
* You need a debug build (`ant -Djmemcheck=NO_MEMCHECK -Dbuild=debug`). 
* Start a VoltDB server
* Get the pid of the VoltDB server (`ps aux | grep org.voltdb.VoltDB | grep -v grep | tr -s ' ' | cut -f2 -d' '`)
* In CLion, go to "Run -> Attach to local process", type the pid you saw, find the process, and select it.
* You soon will see the prompt in the CLion console window says "Debugger attached to process XXXX."
* Now you can set breakpoints in the code. Enjoy debugging!


