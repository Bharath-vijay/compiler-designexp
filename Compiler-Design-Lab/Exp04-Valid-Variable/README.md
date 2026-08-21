# Ex.No 4 — Valid Variable (Letter followed by Letters/Digits)

## AIM
To write a program to recognize a valid variable which starts with a letter followed by any number
of letters or digits using FLEX and BISON.

## ALGORITHM

### FLEX
1. Declare the required header files and variable declarations within `%{ ... %}`.
2. FLEX requires regular expressions/patterns to identify tokens (lexemes) for recognizing a valid variable.
3. FLEX calls `yywrap()` after input is over — return 1 when done, or 0 if more processing is needed.

### BISON
1. Declare the required header files and variable declarations within `%{ ... %}`.
2. Define tokens in the first section and define the associativity of the operations.
3. Mention the grammar productions and the action for each production.
4. `$$` refers to the top of the stack position; `$1`, `$2` refer to the first/second stack values.
5. Call `yyparse()` to initiate the parsing process.
6. `yyerror()` is called when none of the productions in the grammar match the input.

## PROCEDURE
1. Create `valvar.l` — define token patterns for letters and digits, returned as `LET` and `DIG`.
2. Create `valvar.y` — define grammar rules recognizing valid variable names (start with a letter,
   followed by letters or digits).
3. Compile:
   ```
   flex valvar.l
   bison -d valvar.y
   gcc lex.yy.c valvar.tab.c -o valvar -lfl
   ```
4. Run `./valvar` and test inputs like `abc1`, `var123`, `1abc`.
5. Observe whether the variable is valid or invalid.

## PSEUDOCODE
```
BEGIN
    TOKENIZE each character as LETTER or DIGIT
    PARSE using grammar:
        var -> var DIGIT | var LETTER | LETTER
    IF first character is a LETTER and rest are LETTER/DIGIT THEN
        PRINT "Valid variable"
    ELSE
        PRINT "Invalid variable"
END
```

## PROGRAM CODE
See [`valvar.l`](./valvar.l) and [`valvar.y`](./valvar.y)

## OUTPUT
```
$ flex valvar.l
$ bison -d valvar.y
$ gcc lex.yy.c valvar.tab.c -o valvar -lfl

$ ./valvar
Enter the variable:
add
Valid variable

$ ./valvar
Enter the variable:
add1
Valid variable

$ ./valvar
Enter the variable:
1add
Invalid variable
```

## RESULT
Thus the program to recognize a valid variable which starts with a letter followed by any number of
letters or digits using FLEX and BISON was executed and verified successfully.
