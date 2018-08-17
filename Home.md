<img src="https://github.com/umbcsops/j--/wiki/imgs/cover_large.jpg" align=right alt="textbook cover" height=280px width=185px>

**Note: Java Documentation and Java2HTML will no longer be hosted once the old site closes.**

Welcome to the companion wiki for the book _Introduction to Compiler Construction in a Java
World_ by Bill Campbell, Swami Iyer, and Bahar Akbal-Deliba&#351;, published by
[CRC Press](http://www.crcpress.com/). In this wiki, current and prospective users of the
book can find information about its contents and get an up-to-date list of known errors in
the text.

To get the fully-documented Java code for the compiler run `ant javadoc` and `ant j2h`.
If you want to keep the documentation from being cleaned by Apache Ant (`ant clean`) comment
out line 459 and line 460 in `build.xml`.

<br>

## Description of the book

### Features

* Presents a hands-on introduction to compiler construction, Java technology, and
  software engineering principles
* Teaches how to fit code into existing projects
* Describes a JVM-to-MIPS code translator, along with optimization techniques
* Discusses well-known compilers from Oracle, IBM, and Microsoft
* Includes end-of-chapter exercises that encourage students to write tests,
  re-factor code, and create new code
* Provides fully documented Java code for the accompanying _j--_ compiler

### Summary

Immersing students in Java and the Java Virtual Machine (JVM), 
_Introduction to Compiler Construction in a Java World_ enables a deep understanding
of the Java programming language and its implementation. The text focuses on design,
organization, and testing, helping students learn good software engineering skills and
become better programmers.

The book covers all of the standard compiler topics, including lexical analysis, parsing,
abstract syntax trees, semantic analysis, code generation, and register allocation. The
authors also demonstrate how JVM code can be translated to a register machine, specifically
the MIPS architecture. In addition, they discuss recent strategies, such as just-in-time
compiling and hotspot compiling, and present an overview of leading commercial compilers.
Each chapter includes a mix of written exercises and programming projects.

By working with and extending a real, functional compiler, students develop a hands-on
appreciation of how compilers work, how to write compilers, and how the Java language behaves.
They also get invaluable practice working with a non-trivial Java program of more than 30,000 lines
of code.