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
* _page 226_

   The sentence starting with "The `i` and `j` must be tested to make sure each is greater than or equal **than** zero ..."

   Should be -

   "The `i` and `j` must be tested to make sure each is greater than or equal to zero ..."

# **Old list**
