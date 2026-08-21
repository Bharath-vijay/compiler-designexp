# Ex.No 5 — Valid C Control Structure Syntax (if-else, for, while, switch-case)

## AIM
To write a program to recognize a valid control structure syntax of C language (such as for loop,
while loop, if-else, if-else-if, switch-case, etc.) using FLEX and BISON.

## ALGORITHM

### FLEX
1. Start with required header files and token declarations.
2. Define regular expressions for control keywords such as `if`, `else`, `for`, `while`, `switch`, `case`, etc.
3. Return appropriate tokens for each keyword to BISON.

### BISON
1. Include header files and token declarations.
2. Define grammar rules to match valid syntax for: if statement, if-else / if-else-if ladder,
   while and for loops, switch-case structure.
3. Implement `yyparse()` to start parsing and `yyerror()` for invalid inputs.

## PROCEDURE
1. Write `control.l` using FLEX to tokenize control structure keywords.
2. Write `control.y` using BISON to define grammar rules for C control structures.
3. Compile and execute:
   ```
   flex control.l
   bison -d control.y
   gcc lex.yy.c control.tab.c -o control -lfl
   ./control
   ```
4. Input sample control structures in C-style syntax to check for validation.

## PSEUDOCODE
```
BEGIN
    TOKENIZE keywords (if, else, for, while, switch, case, default), ID, NUM, delimiters, relops
    PARSE using grammar:
        stmt -> if_stmt | while_stmt | for_stmt | switch_stmt
        if_stmt -> IF (cond) stmt [ELSE stmt]
        while_stmt -> WHILE (cond) stmt
        for_stmt -> FOR (ID=NUM; cond; ID=ID) stmt
        switch_stmt -> SWITCH (ID) { case_list }
    IF input matches grammar THEN
        PRINT "Valid control structure syntax."
    ELSE
        PRINT "Invalid control structure syntax."
END
```

## PROGRAM CODE
See [`control.l`](./control.l) and [`control.y`](./control.y)

## OUTPUT
```
$ flex control.l
$ bison -d control.y
$ gcc lex.yy.c control.tab.c -o control -lfl
$ ./control
Enter a C control structure syntax:
if (x < 5) { y = 10; }
Valid control structure syntax.
```

## RESULT
Thus the program to recognize a valid control structure syntax of C language (For loop, while loop,
if-else, if-else-if, switch-case, etc.) using FLEX and BISON was executed and verified successfully.
