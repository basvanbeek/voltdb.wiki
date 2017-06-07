## Code Conventions

Our code conventions are not as comprehensive as some projects. In general, try to make code look like other code and try to make code look as good as possible. If you have questions, we'll happily review code. Items below marked with **(Hard Rule)** are enforced by our source code checker mentioned at the end of the page.

* All files have an appropriate license, see below. **(Hard Rule)**
* No tabs anywhere in any source file. **(Hard Rule)**
* No trailing whitespace on lines. **(Hard Rule)**
* Java code must follow Java [secure coding standards](http://www.oracle.com/technetwork/java/seccodeguide-139067.html). **(Hard Rule)**
* Any use of C standard library code must follow C [secure coding standards](http://www.open-std.org/JTC1/SC22/wg14/www/docs/n1225.pdf) (pdf). **(Hard Rule)**
* 4-space indent.
* "m_" prefix for instance/member variables.
* No hard line length rule, but we specifically don't break at 80 columns. 120 is probably more reasonable.
* **JAVA:** Lowercase first letter camel case for variables. Capital first letter camel case for types/classes. All caps for static final constants.
* **C++:** Same rules about the case of first letters and constants. (We have poor consistency between underscores and camel case.) 
* Most Java classes have member variables declared at the top.
* Most C++ classes have member variables declared at the bottom.
* Control statements (if, while, etc) always use braces, even for one-liners.

## Appropriate Licenses

Our distribution is licensed under the [AGPL3](https://www.gnu.org/licenses/agpl-3.0.en.html) and is copyright [VoltDB Inc.](http://voltdb.com).

Code written for VoltDB has two main licenses. The product code in [/src](https://github.com/VoltDB/voltdb/tree/master/src) is licensed under AGPLv3. The test code in [/tests](https://github.com/VoltDB/voltdb/tree/master/tests) is licensed under [MIT/X11](http://en.wikipedia.org/wiki/MIT_License). Since some of the code is AGPL3, the whole kit is AGPL3. So why license the test code differently? If you want to take any of the test code to test your VoltDB projects, or to test other software, you are not bound by the AGPL3. If you make improvements, we'd love it if you contributed them back to us, but it's not legally required.

Note that we integrate a lot of third party code with VoltDB. All the third party code has AGPL3 compatible licenses and is used according to the terms of both the original license and the AGPL. We have made some changes to some of the third-party code we integrate. When the changes are significant, we make license the _changes_ to the original files as AGPL3 with VoltDB copyright. The original versions of the file are still licensed by the original copyright holder under the original license. The header at the top of the file should make that clear.

So the VoltDB source typically has two licensing related headers at the top of its code.

* [gpl3_voltdb.txt](https://github.com/VoltDB/voltdb/blob/master/tools/approved_licenses/gpl3_voltdb.txt) for GPL3 Java and C++ source.
* [mit_x11_voltdb.txt](https://github.com/VoltDB/voltdb/blob/master/tools/approved_licenses/mit_x11_voltdb.txt) for MIT/X11 Java and C++.

Files that were originally third-party code with significant changes may have a different, hybrid header ([example](https://github.com/VoltDB/voltdb/blob/master/tools/approved_licenses/gpl3_hstore_and_voltdb.txt)). Code from the H-Store project is the most exemplary of this kind of file.

## licensecheck.py - Our Code Checking Tool

We have a tool that runs as part of our standard test suite (`ant check`) called _licensecheck.py_. It lives in [/tools/licensecheck.py](https://github.com/VoltDB/voltdb/blob/master/tools/licensescheck.py). You can run it by itself using `ant licensecheck`.

It checks that every first-party source file has an appropriate header describing copyright and license for that file. There are a set of enforced rules that verify that code in certain folders can only have certain licenses. For example, it checks that files in /src don't have an MIT/X11 license.

It also checks for two whitespace rules.

* Lines don't end in trailing whitespace.
* No tabs anywhere in the file.