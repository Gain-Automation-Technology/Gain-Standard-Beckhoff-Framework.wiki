
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/ProgramError/FB_ProgramError.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/AlarmManagement/ProgramError/FB_ProgramError.TcPOU)

# FB_ProgramError (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_ProgramError {
        +m_CmdReset()
        +m_CmdSet()
        +m_Main()
        +p_bStaError
        +p_stLastErrorData
        +p_sInstancePath : FB_Base
        +i_bReqReset : BOOL
        +q_bStaError : BOOL
        +q_bStaArrayFull : BOOL
        +s_stLastErrorData : ST_ProgramError
        +s_astErrorData : ARRAY[0..Param_System.c_nMaxNrOfProgramErrors-1] OF ST_ProgramError
    }

    class FB_Base {
    }

    FB_ProgramError --|> FB_Base : extends

    class ITF_ProgramError {
        <<interface>>
    }

    FB_ProgramError ..|> ITF_ProgramError : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_bReqReset | Input | BOOL | FB_ProgramError | Reset all program errors on rising edge |
| m_CmdReset | Method |  | FB_ProgramError | Methode to reset all program errors |
| m_CmdSet | Method |  | FB_ProgramError | Methode to set a program error and write to the logs |
| m_Main | Method |  | FB_ProgramError | Main method of the FB |
| q_bStaArrayFull | Output | BOOL | FB_ProgramError | Maximum number of program errors has been exceeded, no more errors are logged |
| q_bStaError | Output | BOOL | FB_ProgramError | One or more program errors are active |
| p_bStaError | Property | BOOL | FB_ProgramError | If true, the alarm is active. |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |
| [p_stLastErrorData](ST_ProgramError-%28DUT%29-GBL) | Property | ST_ProgramError | FB_ProgramError | Data of the last program error |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqReset` | `BOOL` | `` | Reset all program errors on rising edge |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaError` | `BOOL` | `` | One or more program errors are active |
| `q_bStaArrayFull` | `BOOL` | `` | Maximum number of program errors has been exceeded, no more errors are logged |



## Methods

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
