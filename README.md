# Arbitrary Precision Calculator

A command-line calculator developed in C that performs arithmetic operations on very large numbers beyond the limits of built-in data types such as `int`, `long`, and `long long`.

The project uses a doubly linked list to store individual digits of large numbers and perform arithmetic operations digit by digit.

## Features

- Addition of large numbers
- Subtraction of large numbers
- Multiplication of large numbers
- Division of large numbers
- Supports positive and negative numbers
- Validates operands and operator
- Handles division-by-zero errors
- Removes leading zeros from the result
- Performs calculations beyond standard integer limits

## Technologies Used

- C Programming
- Doubly Linked List
- Dynamic Memory Allocation
- Command-Line Arguments
- Makefile

## Project Structure

```text
Arbitrary-Precision-Calculator/
├── main.c
├── addition.c
├── subtraction.c
├── multiplication.c
├── division.c
├── validation.c
├── apc.h
├── Makefile
├── README.md
└── .gitignore
```

## File Description

| File | Description |
| --- | --- |
| `main.c` | Controls program execution and selects the operation |
| `addition.c` | Performs addition of large numbers |
| `subtraction.c` | Performs subtraction of large numbers |
| `multiplication.c` | Performs multiplication of large numbers |
| `division.c` | Performs division of large numbers |
| `validation.c` | Validates operands, operator, and division by zero |
| `apc.h` | Contains structures and function declarations |
| `Makefile` | Automates compilation |

## Supported Operations

| Operator | Operation |
| --- | --- |
| `+` | Addition |
| `-` | Subtraction |
| `x` | Multiplication |
| `/` | Division |

> The `x` operator is used for multiplication because `*` is treated as a wildcard by the shell.

## Compilation

Using GCC:

```bash
gcc main.c addition.c subtraction.c multiplication.c division.c validation.c -o apc
```

Using Makefile:

```bash
make
```

## Usage

```bash
./apc <operand1> <operator> <operand2>
```

### Addition

```bash
./apc 123456789123456789 + 987654321987654321
```

Output:

```text
1111111111111111110
```

### Subtraction

```bash
./apc 987654321987654321 - 123456789123456789
```

Output:

```text
864197532864197532
```

### Multiplication

```bash
./apc 123456789 x 987654321
```

Output:

```text
121932631112635269
```

### Division

```bash
./apc 987654321987654321 / 123456789
```

Output:

```text
8000000072
```

### Negative Numbers

```bash
./apc -123456789 + 987654321
```

Output:

```text
864197532
```

## How It Works

1. The program receives two operands and one operator through command-line arguments.
2. It validates the operands and operator.
3. The sign of each operand is identified.
4. Each digit of the operands is stored in a doubly linked list.
5. Based on the operator and signs, the appropriate arithmetic function is called.
6. Arithmetic is performed digit by digit, similar to manual calculation.
7. Carry or borrow values are handled during the operation.
8. Leading zeros are removed from the result.
9. The final result is displayed with the correct sign.

## Why Doubly Linked List?

A doubly linked list is used because arithmetic operations are performed from the least significant digit to the most significant digit.

It allows:

- Easy traversal in both directions
- Storage of very large numbers
- Efficient insertion of result digits
- Handling of carry and borrow values

## Input Validation

The program checks for:

- Correct number of command-line arguments
- Valid operator: `+`, `-`, `x`, or `/`
- Valid numeric operands
- Optional `+` or `-` sign in operands
- Division by zero

Example error:

```bash
./apc 123456789 / 0
```

Output:

```text
Error: Division by zero is not allowed
```

## Concepts Used

- Doubly linked list
- Pointers
- Structures
- Dynamic memory allocation
- String handling
- Command-line arguments
- Modular programming
- Carry and borrow handling

## Limitations

- Supports integer arithmetic only
- Decimal numbers are not supported
- Division returns the quotient only
- Only one operation can be performed at a time

## Author

Developed as a C programming project to understand data structures and arithmetic operations on numbers beyond the limits of built-in data types.
