[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/ProgramError/F_ProgramError_Set.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/AlarmManagement/ProgramError/F_ProgramError_Set.TcPOU)

# F_ProgramError_Set (FUNCTION)

## Class Diagram

```mermaid
classDiagram
    class F_ProgramError_Set {
        +i_sInstancePath
        +i_sMsgVar1
        +i_sMsgVar2
        +i_sMsgVar3
    }
```

## Total Members Overview

| Name | Type | Member Type | Description |
| ---- | ---- | ----------- | ----------- |
| `i_sInstancePath` |`T_MaxString`| Input |  |
| `i_sMsgVar1` |`STRING(150)`| Input | 1th aditional alarm variable/text |
| `i_sMsgVar2` |`STRING(150)`| Input | 2nd aditional alarm variable/text |
| `i_sMsgVar3` |`STRING(150)`| Input | 3rd aditional alarm variable/text |

## Description

Function to set a program error, used throughout the program.

## Declaration

```st
(* Function to set a program error, used throughout the program. *)
FUNCTION F_ProgramError_Set
VAR_INPUT
	i_sInstancePath			: T_MaxString;
	i_sMsgVar1				: STRING(150);			// 1th aditional alarm variable/text
	i_sMsgVar2				: STRING(150);			// 2nd aditional alarm variable/text
	i_sMsgVar3				: STRING(150);			// 3rd aditional alarm variable/text
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_sInstancePath` | `T_MaxString` | `` |  |
| `i_sMsgVar1` | `STRING(150)` | `` | 1th aditional alarm variable/text |
| `i_sMsgVar2` | `STRING(150)` | `` | 2nd aditional alarm variable/text |
| `i_sMsgVar3` | `STRING(150)` | `` | 3rd aditional alarm variable/text |
