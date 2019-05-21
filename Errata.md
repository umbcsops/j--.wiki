<a name="top"/>
This errata page contains new errors found in the book. For the errata list from
the old site refer to the (Old Errata (PDF)) for the download of the PDF.
If you find any additional errors please let us know by making an issue and using
the label "Book Error".

## Contents

* [Ch. 2: Lexical Analysis][Ch2]
* [Ch. 3: Parsing][Ch3]
* [Ch. 5: JVM Code Generation][Ch5]
* [Ch. 6: Translating JVM to MIPS Code][Ch6]
* [Ch. 7: Register Allocation][Ch7]
* [Appendix](https://github.com/umbcsops/j--/wiki/Errata#appendix)
* [Old Errata (PDF)](https://github.com/umbcsops/j--/wiki/pdfs/errata.pdf)

[Ch2]: https://github.com/umbcsops/j--/wiki/Errata#chapter-2-lexical-analysis
[Ch3]: https://github.com/umbcsops/j--/wiki/Errata#chapter-3-parsing
[Ch5]: https://github.com/umbcsops/j--/wiki/Errata#chapter-5-jvm-code-generation
[Ch6]: https://github.com/umbcsops/j--/wiki/Errata#chapter-6-translating-jvm-code-to-mips-code
[Ch7]: https://github.com/umbcsops/j--/wiki/Errata#chapter-7-register-allocation

***

### Chapter 2: Lexical Analysis

* _page 29_

   The sequence of tokens has extra brackets, which are highlighted as code below.

   package, pass, ;, import, java, ., lang, ., System, ;,
   public, class, Factorial, {,
   
   public, static, int, factorial, (, int, n, ), {,
   if, (, n, <=, 0, ), `}`, return, 1, ;, else, return, n, *, factorial, (, n, -, 1, ), `}`, ;, },
   public, static, void, main, (, String, [, ], args, ), `}`, {, int, x, =, n, ;, System, ., out,
   ., println, (, x, +, "! = ", +, factorial, (, x, ), ), `}`, ;, }, static, int, n, =, 5, ;, }

* _page 33_
   
   Figure 2.3, the transition from the start state to the id state should
   not have digit.

* _page 45_

   The figure at the top of the page should not have state 5 as a final
   state.

* _page 56_

   The code below is missing a left curly bracket before `commentDepth -= 1`:
   ```
   <COMMENT> SKIP: { "*)"
       commentDepth -= 1;
       SwitchTo( commentDepth == 0 ? DEFAULT : COMMENT ); } }
   ```
   Should be -
   ```
   <COMMENT> SKIP: { "*)"
       { commentDepth -= 1;
         SwitchTo( commentDepth == 0 ? DEFAULT : COMMENT ); } }
   ```

[Back to top](#top)
***

### Chapter 3: Parsing
* _page 89_

   The sentence starting with "In the second iteration (`i = 1, j = 2`), the rule ..."
   
   Should be -
   
   "In the second iteration (`i = 2, j = 1`), the rule ..."

[Back to top](#top)
***

### Chapter 5: JVM Code Generation
* _page 173_

   The code `output.addClass(mods, "Square", "java/lang/Object", false);` is missing
   the superInterfaces argument and the bullet point.

   Should be - 

   `output.addClass(mods, "Square", "java/lang/Object", null, false);` and
   the bullet point addition:
   "`null` indicates that the class has no direct super interfaces, and"
   along with removing the ", and" for the super class bullet point

* _page 194_

   The do-while statement is missing a minus sign, which should be:
   ```java
   do {
       sum = sum + i;
       i = i - 1;
   } while (i > 0);
   ```

[Back to top](#top)
***

### Chapter 6: Translating JVM Code to MIPS Code
* _page 225_

   In the Lifting Loop Invariant Code section, both code blocks have an extra semicolon in the
   line `j = j + 1`.

* _page 226_

   The sentence starting with "The `i` and `j` must be tested to make sure each is greater
   than or equal **than** zero ..."

   Should be -

   "The `i` and `j` must be tested to make sure each is greater than or equal to zero ..."

* _page 228_

   The first bullet point with the sentence, "The method `hitToLir()` iterates through ..."

   Should be -

   "The method `hirToLir()` iterates through ..."

[Back to top](#top)
***

### Chapter 7: Register Allocation
* _page 253_

   Algorithm 7.3 with the line `intervals[r].addOrExtendRange(blockFrom, blockRange);`

   Should be - 

   `intervals[r].addOrExtendRange(blockFrom, blockTo);`

* _page 271_

   The stack should be -

   V32, V35, V36, V38, V33, V34, V37

* _page 273_

   The adjacency matrix has 1 typo for i = V36, j = V34. This should be true instead of false.

[Back to top](#top)
***

### Appendix

* _page 308_

   The literals for float are missing a hyphen for the first line and
   the second line should be `. (0-9) [(e|E) [+|-] (0-9) {0-9}] [f|F]`.

* _page 310_

   For memberDecl, `(void | type) <identiier> // method`

   Should be - 
   
   `(void | type) <identifier>`

* _page 311_

   `arrayInitializer ::= { [ variableInitializer {, variableInitializer} [ ] ]`

   Should be -
   
   `arrayInitializer ::= { [ variableInitializer {, variableInitializer} [,] ] }`

* _page 312_

   Level 5 should not have curly brackets.

   Should be -

   ```
   relationalExpression ::= shiftExpression
                            [(< | > | <= | >=) shiftExpression
                            | instanceof referenceType]
   ```

* _page 326_

   The Add Exception Handlers to Method section doesn't provide the details for
   marking the catch blocks and finally block.

   Should be -

   "An exception handler to code a try-catch-finally block ... where `startLabel` marks
   the beginning of where the exception handler should be active, `endLabel` marks the
   end of where the exception handler should be active exclusively, ..."

[Back to top](#top)