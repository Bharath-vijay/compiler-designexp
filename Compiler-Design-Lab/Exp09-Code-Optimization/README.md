# Ex.No 9 — Code Optimization (Constant Folding, Strength Reduction, Algebraic Simplification)

## AIM
To write a program using FLEX and BISON to implement simple code optimization techniques such as
constant folding, strength reduction and algebraic simplification, applied while parsing
three-address code style assignment statements.

## ALGORITHM
1. Use FLEX to tokenize the input statements into identifiers, numbers and operators, passing them to BISON.
2. In BISON, define a grammar for assignment statements of the form `id = expr ;`.
3. While reducing an `expr` production:
   - **Constant Folding**: if both operands are numeric constants, evaluate the operation
     immediately and replace it with the result.
   - **Algebraic Simplification**: apply rules such as `x+0 -> x`, `x-0 -> x`, `x*1 -> x`, `x/1 -> x`.
   - **Strength Reduction**: replace `x*2` with `x+x`.
4. Print the optimized right-hand side once the statement is fully reduced.
5. Repeat for every statement until the input ends.

## PROCEDURE
1. Create `optimize.l` to tokenize identifiers, numbers, and the operators `+ - * / = ;`.
2. Create `optimize.y` with a grammar for assignment statements and expressions.
3. In the semantic actions for each `expr` rule, check whether constant folding, strength reduction,
   or algebraic simplification applies, and print a comment indicating which optimization fired.
4. Compile:
   ```
   flex optimize.l
   bison -d optimize.y
   gcc lex.yy.c optimize.tab.c -o optimize -lfl
   ```
5. Run `./optimize` and enter three-address-code-style statements ending with `;`, terminate input
   with Ctrl+D.
6. Verify that constants are folded, `x*1` / `x/1` / `x+0` / `x-0` are simplified, and `x*2` is
   converted to `x+x`.

## PSEUDOCODE
```
BEGIN
    FOR each expr OP expr reduced during parsing:
        IF both operands are constants THEN
            result = evaluate(operand1, OP, operand2)     // Constant Folding
        ELSE IF OP is '+' or '-' and other operand is 0 THEN
            result = the non-zero operand                  // Algebraic Simplification
        ELSE IF OP is '*' or '/' and other operand is 1 THEN
            result = the other operand                      // Algebraic Simplification
        ELSE IF OP is '*' and operand2 is 2 THEN
            result = operand1 + operand1                    // Strength Reduction
        ELSE
            result = operand1 OP operand2                    // no optimization
    PRINT id = optimized_expr
END
```

## PROGRAM CODE
See [`optimize.l`](./optimize.l) and [`optimize.y`](./optimize.y)

## SAMPLE INPUT
```
a = 2 + 4;
b = d * 1;
c = s * 2;
```

## OUTPUT
```
$ flex optimize.l
$ bison -d optimize.y
$ gcc lex.yy.c optimize.tab.c -o optimize -lfl
$ ./optimize
Enter Three Address Code statements (end with Ctrl+D):
a = 2 + 4;
// Constant Folding: 2 + 4 -> 6
a = 6
b = d * 1;
// Algebraic Simplification: x * 1 -> x
b = d
c = s * 2;
// Strength Reduction: x * 2 -> x + x
c = s + s
```

## RESULT
Thus, the FLEX and BISON program for simple code optimization techniques - constant folding,
strength reduction, and algebraic simplification - was successfully implemented and tested with
various inputs.
