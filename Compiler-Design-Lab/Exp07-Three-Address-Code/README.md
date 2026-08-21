# Ex.No 7 — Three Address Code Generation using LEX and YACC

## AIM
To write a program using FLEX and BISON to generate three-address code (TAC) for a simple
arithmetic expression.

## ALGORITHM

### FLEX
1. Include required headers and define tokens for identifiers, numbers, and operators.
2. Use regular expressions to identify identifiers and numeric constants.
3. Return appropriate tokens to BISON for parsing.

### BISON
1. Declare tokens and define associativity for operators.
2. Use grammar rules to parse arithmetic expressions (e.g., `a = b + c * d`).
3. Generate three-address code during the parsing actions.
4. Maintain a temporary variable counter to represent intermediate results (e.g., `t1 = b * d`).

## PROCEDURE
1. Create `tac.l` — tokenize input using patterns for identifiers, numbers, and operators; pass tokens to BISON.
2. Create `tac.y` — parse arithmetic expressions and generate three-address code using temporary
   variables (t1, t2, ...) during parsing.
3. Compile and run:
   ```
   flex tac.l
   bison -d tac.y
   gcc tac.tab.c lex.yy.c -o tac -lfl
   ./tac
   ```
4. Input an arithmetic expression like `a = b + c * d` and view the generated three-address code.

## PSEUDOCODE
```
BEGIN
    TOKENIZE identifiers, numbers, operators
    PARSE expression using grammar with precedence
    ON reducing expr OP expr:
        temp = new temporary variable (t1, t2, ...)
        PRINT temp = operand1 OP operand2
        RETURN temp as the value of this sub-expression
    ON reducing ID = expr:
        PRINT ID = expr_result
END
```

## PROGRAM CODE
See [`tac.l`](./tac.l) and [`tac.y`](./tac.y)

## OUTPUT
```
$ flex tac.l
$ bison -d tac.y
$ gcc tac.tab.c lex.yy.c -o tac -lfl
$ ./tac
Enter the expression:
a = b + c * d
t1 = c * d
t2 = b + t1
a = t2
```

## RESULT
Thus, the program to generate three-address code using FLEX and BISON was executed and verified successfully.
