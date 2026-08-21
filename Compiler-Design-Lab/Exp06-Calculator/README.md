# Ex.No 6 — Calculator using LEX and YACC

## AIM
To write a program to implement a Calculator using FLEX and BISON.

## ALGORITHM
1. Start the program.
2. In the definitions part of the FLEX file, include the regular definition for a digit.
3. In the rules part of the FLEX file, specify the pattern for a number and its action
   (return `NUM` with the numeric value in `yylval`) in `cal.l`.
4. In the BISON program, define grammar rules so that all the arithmetic operations +, -, *, /
   are evaluated using operator precedence.
5. Display error if the input does not match the grammar.
6. Provide the input.
7. Verify the output.
8. End.

## PROCEDURE
1. Create `cal.l` and define patterns to identify numbers using regular expressions.
2. For matched digits, return the token `NUM` and store the number using `yylval`.
3. Create `cal.y` to define grammar rules for arithmetic expressions using BISON.
4. Include operator precedence and associativity using `%left` and `%right`.
5. Add rules to evaluate expressions like `E + E`, `E - E`, `E * E`, and `E / E`.
6. Compile:
   ```
   flex cal.l
   bison -d cal.y
   gcc lex.yy.c cal.tab.c -o calc -lfl
   ```
7. Run `./calc`, enter arithmetic expressions and view the result.
8. Test with multiple expressions to verify both valid and invalid cases.

## PSEUDOCODE
```
BEGIN
    TOKENIZE numbers as NUM (store numeric value)
    PARSE using grammar with precedence:
        E -> E + E | E - E | E * E | E / E | NUM
    EVALUATE expression bottom-up as parsing proceeds
    PRINT "Answer: " + result
END
```

## PROGRAM CODE
See [`cal.l`](./cal.l) and [`cal.y`](./cal.y)

## OUTPUT
```
$ flex cal.l
$ bison -d cal.y
$ gcc lex.yy.c cal.tab.c -o calc -lfl
$ ./calc
Enter the expression:
2+2
Answer: 4
```

## RESULT
Thus the program for implementing a calculator using FLEX and BISON was executed and verified successfully.
