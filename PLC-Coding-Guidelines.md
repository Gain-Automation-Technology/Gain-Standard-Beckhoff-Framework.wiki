# Introduction

This page defines the PLC coding guidelines for Gain Automation Technology.It is intended for all engineers working with the Gain Standard Beckhoff Framework (GSBF).The purpose of this document is to ensure consistent, readable, and maintainable PLC code across all projects.

## Tabel of contents
- [Introduction](#introduction)
  - [Tabel of contents](#tabel-of-contents)
- [References](#references)
- [Naming Rules](#naming-rules)
- [Commenting Rules](#commenting-rules)
    - [Example](#example)
- [Coding Practice Rules](#coding-practice-rules)
  - [General Rules](#general-rules)
  - [Preferred Data Types](#preferred-data-types)
  - [Data Type Conversion](#data-type-conversion)
    - [Example](#example-1)
  - [Comparison Rules](#comparison-rules)
    - [Example](#example-2)
  - [Language Rules](#language-rules)
  - [Formatting Rules](#formatting-rules)
    - [Examples](#examples)
- [Multiline Statements](#multiline-statements)
    - [Example](#example-3)
    - [Calculation Example](#calculation-example)


# References

- PLCopen Coding Guidelines version 1.0 (see  [PLCopen Coding Guidelines](https://www.plcopen.org/guidelines/))

# Naming Rules

All objects and variables must include a prefix that defines type and scope.
No object or variable may be declared without a prefix.
Refer to the PLC naming convention page ([Naming conventions](https://github.com/Gain-Automation-Technology/Gain-Standard-Beckhoff-Framework/wiki/Naming-Conventions)).

# Commenting Rules

Comments must describe the intention of the code.
All elements must be commented.
Use single-line comments in code.
Multiline comments are only allowed in formal parameter lists.
Default language for comments is English.

### Example

```pascal
(* Multiline 
comment *)

VAR
    s_nValue1 : DINT;
END_VAR

// Single line comment
s_nValue1 := s_nValue1 + 1;
```

# Coding Practice Rules

## General Rules

All code must be used in the application.
Dead code is not allowed.
Unused variables are not allowed.
Applications must be well designed before implementation.
Use object-oriented principles such as modularization and encapsulation.
- Limit the use of global variables.
- If global variables are used, always qualify the global variable list.
- Avoid using jump and return statements.
- Avoid using actions.
- Avoid using the binary selection operator SEL.

## Preferred Data Types

Use DINT for integer values.
Use LREAL for floating point values.

## Data Type Conversion

Avoid rounding and calculation errors by explicitly converting data types.
Prefer overloaded conversion functions.

### Example
```pascal
VAR
    s_nValue1 : DINT;
    s_fValue2 : LREAL;
    s_nResult : DINT;
END_VAR

// Acceptable
s_nResult := s_nValue1 * TO_DINT(s_fValue2);

// Preferred
s_nResult := TO_DINT(TO_LREAL(s_nValue1) * s_fValue2);
```

## Comparison Rules
Do not use equality or inequality for floating point, time, or physical values.

Use only:
```pascal
<  
<=  
>  
>=  
```
### Example

```pascal
IF s_tonDelay.ET >= T#5S THEN
    // Execute code
END_IF
```

## Language Rules

Structured Text is the preferred IEC 61131-3 language.

## Formatting Rules

- Use 4 spaces for indentation.
- Maximum line length is 120 characters.
- Use a single space around operators and assignments.
- Do not use spaces for unary operators.
- Do not use space after '(' or before ')'.
- Use one space before '(' and after ')' in expressions.
- Do not use space before '(' in function calls.
- Do not use space before ';'.
- Use one space after ':' in declarations.
- Do not use trailing whitespace.
- Use one space after commas.
- Do not use spaces inside array brackets.
- Place THEN or DO on the same line as IF or WHILE when possible.
- Use AND instead of &.
- Use TRUE and FALSE instead of 0 and 1.
- Align parameter types in parameter lists.

### Examples

```pascal
IF s_tonDelay.ET >= T#5S THEN
    s_nValue1 := 20;
END_IF
```

```pascal
s_nValue1 := 50 + 20;
s_fbFunction1(i_bReqStart := TRUE);
```

```pascal
s_nValue1 := 50 - -20;
```

```pascal
s_nValue1 := (50 + 20);
```

```pascal
s_nValue1 := 30 * (50 + 20);
s_bStaState1 := (s_nValue1 <= 30) OR (s_nValue1 >= 50);
```

```pascal
s_fbFunction1(i_bReqStart := TRUE, i_bReqStop := FALSE);
```

```pascal
VAR
    s_astList_Build : ARRAY[1..10] OF ST_AlarmManager_ListEntry;
END_VAR

s_astList_Build[2].sPath := 'Text';
```

```pascal
s_bStaState1 := (s_nValue1 >= 30) AND (s_nValue1 <= 50);
```

```pascal
s_fbFunction1(i_bReqStart := TRUE);
```

# Multiline Statements

- When splitting expressions over multiple lines:
- Start each new line with the operator.
- Place THEN or DO on a new line without indentation.

### Example

```pascal
IF s_bStaDeviceReady
    AND s_bStaPressureOk
    AND NOT s_bStaMaintenanceRequired
THEN
    _m_RunCode();
END_IF
```

### Calculation Example

```pascal
s_nReturnValue := (s_nInput1
    + s_nInput2)
    * c_nByteOffset;
```
