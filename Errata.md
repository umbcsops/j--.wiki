# **New list**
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
* _page 89_

   The sentence starting with "In the second iteration (`i = 1, j = 2`), the rule ..."
   
   Should be -
   
   "In the second iteration (`i = 2, j = 1`), the rule ..."

* _page 194_

   The do-while statement is missing a minus sign, which should be:
   ```java
   do {
       sum = sum + i;
       i = i - 1;
   } while (i > 0);
   ```

* _page 226_

   The sentence starting with "The `i` and `j` must be tested to make sure each is greater
   than or equal **than** zero ..."

   Should be -

   "The `i` and `j` must be tested to make sure each is greater than or equal to zero ..."

* _page 228_

   The first bullet point with the sentence, "The method `hitToLir()` iterates through ..."

   Should be -

   "The method `hirToLir()` iterates through ..."

* _page 310_

   For memberDecl, `(void | type) <identiier> // method`

   Should be - 
   
   `(void | type) <identifier>`

* _page 311_

   `arrayInitializer ::= { [ variableInitializer {, variableInitializer} [ ] ]`

   Should be -
   
   `arrayInitializer ::= { [ variableInitializer {, variableInitializer} [,] ] }`

# **Old list**
