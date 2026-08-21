# Ex.No 8 — Type Checking using LEX and YACC

## AIM
To write a program using FLEX and BISON to implement type checking of variables in simple
declarations and expressions, using a symbol table built during parsing.

## ALGORITHM
1. Start the program.
2. Use FLEX to tokenize keywords (`int`, `float`), identifiers, numbers and operators, passing them to BISON.
3. In BISON, define grammar rules for declaration statements and assignment statements.
4. On a declaration (e.g. `int a;`), insert the variable name and its type into the symbol table.
5. On an assignment (e.g. `a = b + c;`), look up the types of the result variable and operands in the symbol table.
6. If a variable used is not found in the symbol table, report it as undefined.
7. If all types match, print "No type mismatch"; otherwise print "Type mismatch".
8. End the program.

## PROCEDURE
1. Create `typecheck.l` — define patterns for keywords (`int`, `float`), identifiers, numbers, and
   operators; return tokens to BISON.
2. Create `typecheck.y` — define grammar rules for declarations and expressions; maintain a symbol
   table (array of name/type pairs) filled in on each declaration; on each assignment, verify that
   the operand types and result type match and print the outcome.
3. Compile:
   ```
   flex typecheck.l
   bison -d typecheck.y
   gcc lex.yy.c typecheck.tab.c -o typecheck -lfl
   ```
4. Run `./typecheck`, input variable declarations and expressions, ending each statement with `;`.
5. Test with correctly typed expressions, mismatched types, and undeclared variables.

## PSEUDOCODE
```
BEGIN
    symbol_table = empty

    ON declaration (TYPE ID ;):
        insert(ID, TYPE) into symbol_table

    ON assignment (ID = expr ;):
        lt = typeOf(ID)
        rt = typeOf(expr)     // computed recursively from operands
        IF lt == "undefined" THEN PRINT "Undefined variable"
        ELSE IF lt == rt THEN PRINT "No type mismatch"
        ELSE PRINT "Type mismatch"
END
```

## PROGRAM CODE
See [`typecheck.l`](./typecheck.l) and [`typecheck.y`](./typecheck.y)

## OUTPUT
```
$ flex typecheck.l
$ bison -d typecheck.y
$ gcc lex.yy.c typecheck.tab.c -o typecheck -lfl

$ ./typecheck
Enter declarations and expressions:
int a;
int b;
int c;
a = b * c;
No type mismatch in expression: a = ...

$ ./typecheck
Enter declarations and expressions:
int a;
float b;
int c;
a = b + c;
Type mismatch in assignment to a
```

## RESULT
Thus, the FLEX and BISON program for type checking was successfully implemented. The program
builds a symbol table from declarations and checks type consistency in assignment expressions.
