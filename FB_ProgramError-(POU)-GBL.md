# FB_ProgramError (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/ProgramError/FB_ProgramError.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/AlarmManagement/ProgramError/FB_ProgramError.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_ProgramError {
        +i_bReqReset: BOOL
        +q_bStaError: BOOL
        +q_bStaArrayFull: BOOL
        +m_CmdReset()
        +m_CmdSet()
        +m_Main()
        +m_AddHmi(): BOOL
        +p_bStaError
        +p_stLastErrorData
    }

    class FB_Base {
    }

    FB_ProgramError --|> FB_Base : extends

    class ITF_ProgramError {
        <<interface>>
    }

    FB_ProgramError ..|> ITF_ProgramError : implements
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_ProgramError`

## Related Components

This POU uses the following components:- `ST_ProgramError`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqReset` |`BOOL`| `` | Reset all program errors on rising edge |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaError` |`BOOL`| `` | One or more program errors are active |
| `q_bStaArrayFull` |`BOOL`| `` | Maximum number of program errors has been exceeded, no more errors are logged |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_stLastErrorData` |[ST_ProgramError](ST_ProgramError-%28DUT%29-GBL)| `` |  |
| `s_astErrorData` |`ARRAY[0..Param_System.c_nMaxNrOfProgramErrors-1] OF ST_ProgramError`| `` |  |


## Methods

<details>
<summary><strong>_m_AddLastError</strong></summary>

Add last error to the array of errors if it was not already there. 
Return TRUE when last error is added to array or array is full and last error is not in the array.

</details>

<details>
<summary><strong>m_CmdReset</strong></summary>

Methode to reset all program errors

</details>

<details>
<summary><strong>m_CmdSet</strong></summary>

Methode to set a program error and write to the logs

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sInstancePath` | `T_MaxString` | INPUT |  |
| `i_sMsgVar1` | `T_MaxString` | INPUT |  |
| `i_sMsgVar2` | `T_MaxString` | INPUT |  |
| `i_sMsgVar3` | `T_MaxString` | INPUT |  |

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB

</details>

## Properties

<details>
<summary><strong>p_bStaError</strong></summary>

```st
PROPERTY p_bStaError
```

</details>

<details>
<summary><strong>p_stLastErrorData</strong></summary>

```st
PROPERTY p_stLastErrorData
```

</details>

