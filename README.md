# EX-5: RECOGNITION OF THE GRAMMAR aⁿb (WHERE n ≥ 10) USING YACC

## Recognition of the Grammar aⁿb (where n ≥ 10) Using YACC

### Student Details

- **Name:** RISHI BALA KARTHICK K
- **Register Number:** 212225040337
- **Department:** Computer Science and Engineering
- **Date:** 02-12-2026

## Aim

To write a LEX and YACC program to recognize the grammar aⁿb, where n ≥ 10.

## Algorithm

1. Start the program.
2. Write a program in the vi editor and save it with the `.l` extension.
3. In the LEX program, write the translation rules to recognize the characters `a` and `b`.
4. Write a YACC program and save it with the `.y` extension.
5. Define the grammar rules to accept ten or more occurrences of `a` followed by a single `b`.
6. Compile the LEX program using the FLEX compiler to generate `lex.yy.c`.
7. Compile the YACC program using the BISON compiler to generate `y.tab.c`.
8. Compile the generated C files using the GCC compiler.
9. Execute the generated executable file.
10. Enter a string and check whether it is valid or invalid.
11. Stop the program.

## Program

### LEX Program – `exp5_0337.l`

Paste your original LEX program here.

### YACC Program – `exp5_0337.y`

Paste your original YACC program here.

## Compilation and Execution

Execute the following commands in PowerShell.

**Step 1: Compile the LEX program**

```powershell
flex exp5_0337.l
```

**Step 2: Compile the YACC program**

```powershell
bison -dy exp5_0337.y
```

**Step 3: Compile using GCC**

```powershell
gcc y.tab.c lex.yy.c -w -o exp5_0337.exe
```

**Step 4: Execute the program**

```powershell
.\exp5_0337.exe
```

## Output

### 1. Valid Output

**Input:**

```text
aaaaaaaaaab
```

**Output:**
<img width="1490" height="248" alt="image" src="https://github.com/user-attachments/assets/372299d2-8673-465d-8b84-aa6d93e563d3" />



### 2. Invalid Output

**Input:**

```text
aaaaaaaab
```

**Output:**

<img width="1490" height="248" alt="image" src="https://github.com/user-attachments/assets/dc8041c9-2a4b-4c18-a323-a186e57776a0" />

## Result

Thus, the LEX and YACC program to recognize the grammar aⁿb, where n ≥ 10, was executed successfully, and both valid and invalid inputs were verified.
