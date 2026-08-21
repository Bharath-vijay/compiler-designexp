# Ex.No 3 — Valid Arithmetic Expression (+, -, *, /)

## AIM
To write a program to recognize a valid arithmetic expression that uses operators +, -, * and /
using FLEX and BISON.

## ALGORITHM

### FLEX
1. Declare the required header files and variable declarations within `%{ ... %}`.
2. FLEX requires regular expressions to identify valid arithmetic expression tokens (lexemes).
3. FLEX calls `yywrap()` after input is over — return 1 when done, or 0 if more processing is needed.

### BISON
1. Declare the required header files and variable declarations within `%{ ... %}`.
2. Define tokens in the first section and define the associativity of the operations.
3. Mention the grammar productions and the action for each production.
4. `$$` refers to the top of the stack position while `$1`, `$2` refer to respective stack values.
5. Call `yyparse()` to initiate the parsing process.
6. `yyerror()` is called when no productions in the grammar match the input statement.

## PROCEDURE
1. Write the FLEX source file `art_expr.l` — define regex for identifiers, digits, operators, and skip whitespace.
2. Write the BISON source file `art_expr.y` — define tokens and grammar rules for expressions using +, -, *, /.
3. Compile and run:
   ```
   flex art_expr.l
   bison -d art_expr.y
   gcc lex.yy.c art_expr.tab.c -o art_expr -lfl
   ./art_expr
   ```
4. Enter expressions as input — valid expressions print "valid Expression", invalid ones print "Invalid Expression".

## PSEUDOCODE
```
BEGIN
    TOKENIZE input into ID, DIGIT, operators using FLEX
    PARSE using grammar:
        expn -> expn + expn | expn - expn | expn * expn | expn / expn
              | -expn | ( expn ) | DIGIT | ID
    IF input matches grammar THEN
        PRINT "valid Expression"
    ELSE
        PRINT "Invalid Expression"
END
```

## PROGRAM CODE
See [`art_expr.l`](./art_expr.l) and [`art_expr.y`](./art_expr.y)

## OUTPUT
```
$ flex art_expr.l
$ bison -d art_expr.y
$ gcc lex.yy.c art_expr.tab.c -o art_expr -lfl
$ ./art_expr
Enter the Expression
a+b*c-d/e
valid Expression

$ ./art_expr
Enter the Expression
a=b
Invalid Expression
```

## RESULT
Thus the program to recognize a valid arithmetic expression that uses operators +, -, * and / using
FLEX and BISON was executed and verified successfully.
