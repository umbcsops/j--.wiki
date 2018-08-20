## Setting Up _j--_ for Command-Line Execution

1. Go to the [release page](https://github.com/umbcsops/j--/releases) of the
   GitHub repository and pick one of the assets to download.

2. Unpack the zip or tar.gz file into some folder. We will refer to this
   folder as `$j`. **If you clicked on "source code (zip)" or**
   **"source code (tar.gz)" rename the unpacked folder to "j--" before**
   **continuing.**

3. Configure the environment variable PATH to include `$j/j--/bin`.
   Verify that you have configured the PATH variable correctly by typing in the
   command prompt `j--` and this should work in any directory. If you see
   "command not found" then make sure the `PATH` is correct and that the
   permissions within the bin folder are executable.

4. Install [J2SE 8](https://www.java.com/en/download/manual.jsp) or later
   and configure the environment variable `PATH` to include the path to the
   Java binaries. For example, on Windows, `PATH` might include
   `C:\Program Files\Java\jdk1.8.0\bin`.

5. Install [Ant 1.8.2](http://ant.apache.org/bindownload.cgi) or later, set the
   environment variable `ANT_HOME` to point to the folder where it is installed,
   and configure environment variable `PATH` to include `$ANT_HOME/bin`.

6. Test that your installation is correct by running:

```
$j/j--> ant
```

You are now ready to work with the _j--_ compiler. To compile and test the compiler
using Apache Ant, execute the appropriate Ant target as follows:

```
$j/j--> ant <target>
```

If no target is specified, the default (`runCompilerTests`) target is executed.
To obtain a list of available Ant targets, execute the following command:

```
$j/j--> ant help
```

The _j--_ compiler can be executed directly on the command line using the script
`$j/j--/bin/j--`. For example, `$j/j--/tests/pass/HelloWorld.java` can be compiled
using _j--_ as follows:

```
$j/j--> j-- tests/pass/HelloWorld.java
```

The class file `HelloWorld.class` produced under `$j/j--/pass/` can be run as follows:

```
$j/j--> java pass.HelloWorld
```

The full command-line syntax for the `j--` script is as follows:

```
Usage: j-- <options> <source file>
Where possible options include:
  -t  Only tokenize input and print tokens to STDOUT
  -p  Only parse input and print AST to STDOUT
  -pa Only parse and pre-analyze input and print AST to STDOUT
  -a  Only parse, pre-analyze, and analyze input and print AST to STDOUT
  -s  <naive|linear|graph> Generate SPIM code
  -r  <num> Max. physical registers (1-18) available for allocation; default = 8
  -d  <dir> Specify where to place output files; default = .
```

