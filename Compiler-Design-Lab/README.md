# CS4501 — Compiler Design Lab

Chennai Institute of Technology — Department of Computer Science & Engineering
LEX/FLEX & YACC/BISON compiler design lab experiments (July–December 2026).

Each experiment folder contains:
- `README.md` — Aim, Algorithm, Procedure, Pseudocode, Output, and Result
- `.l` (and `.y`) — the actual LEX/FLEX and YACC/BISON source files
- Sample input files where applicable

## Index

| No | Experiment | Folder |
|----|------------|--------|
| 1 | Lexical Analyzer with Symbol Table | [Exp01-Lexical-Analyzer-SymbolTable](./Exp01-Lexical-Analyzer-SymbolTable) |
| 2 | Lexical Analyzer using LEX Tool | [Exp02-Lexical-Analyzer-LEX](./Exp02-Lexical-Analyzer-LEX) |
| 3 | Valid Arithmetic Expression (+ - * /) | [Exp03-Valid-Arithmetic-Expression](./Exp03-Valid-Arithmetic-Expression) |
| 4 | Valid Variable Recognition | [Exp04-Valid-Variable](./Exp04-Valid-Variable) |
| 5 | Valid C Control Structures | [Exp05-Control-Structures](./Exp05-Control-Structures) |
| 6 | Calculator using LEX & YACC | [Exp06-Calculator](./Exp06-Calculator) |
| 7 | Three Address Code Generation | [Exp07-Three-Address-Code](./Exp07-Three-Address-Code) |
| 8 | Type Checking using LEX & YACC | [Exp08-Type-Checking](./Exp08-Type-Checking) |
| 9 | Code Optimization Techniques | [Exp09-Code-Optimization](./Exp09-Code-Optimization) |
| 10 | Compiler Back-End (TAC → 8086 ASM) | [Exp10-Backend-8086](./Exp10-Backend-8086) |

## Build & Run (general pattern)

For LEX-only experiments:
```bash
flex <file>.l
gcc lex.yy.c -o <output> -lfl
./<output> <input_file>
```

For LEX + YACC experiments:
```bash
flex <file>.l
bison -d <file>.y
gcc lex.yy.c <file>.tab.c -o <output> -lfl
./<output>
```
