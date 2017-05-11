## Top Level Files

### Build Files

These include `build-client.xml, build-importers.xml, build.py, build.xml, buildtools.py, and version.txt`

These are files used to make `ant voltdb` work.

 _More detail is needed here._

### Readmes & License

`README.md`

The VoltDB readme. [Click Here](https://github.com/VoltDB/voltdb/blob/master/README.md) to read it.

`README.thirdparty`

This is a list of third party software used in VoltDB or in related software or tests. It includes the licenses for each product for compliance reasons.

### Development Support

`template.classpath` 

This file can be renamed `.classpath` to be used as part of an Eclipse project. It lists all of the code and jar dependencies to work with VoltDB code. Note if you rename it, it will be hidden on most UNIX-esque systems.

### version.txt

This contains the version number the build system uses to make VoltDB binaries and kits. If you change it, you can make VoltDB version 27.90.4 if you like.

## bin

This directory contains binary scripts in Bash or Python. These make up the command line interface to VoltDB and its accompanying tools. Note that many of the Python scripts depend on `/lib/python` to run.

## doc

This folder contains PDF copies of the docs for this particular version of VoltDB. Note that master and development branches may not have docs for new features until release.

## examples

This directory contains VoltDB examples applications in Java and a special HOWTOs folder than contains markdown files explaining how to modify the examples to accomplish different things, like adding SSL or running in a cluster.

## lib

This directory primarily contains Java jars that VoltDB (or other VoltDB tools) use to run. 

It also contains the `python` dir which has the Python code the CLI relies on. 

Finally, it has an `extension` dir which users can add jars to to use within VoltDB procedures and other user supplied code. Note that the contents of `extension` must be identical (to the bit) on all nodes in a VoltDB cluster.

## src

_coming soon_

## tests

_coming soon_

## third party

_coming soon_

## tools

_coming soon_

## voltdb

_coming soon_