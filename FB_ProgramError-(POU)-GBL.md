

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_ProgramError (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/ProgramError/FB_ProgramError.TcPOU](GBL/POUs/1_Management_Layer/AlarmManagement/ProgramError/FB_ProgramError.TcPOU)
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

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_ProgramError | m_CmdReset | Method | Methode to reset all program errors |
| FB_ProgramError | m_CmdSet | Method | Methode to set a program error and write to the logs |
| FB_ProgramError | m_Main | Method | Main method of the FB |
| FB_ProgramError | p_bStaError | Property |  |
| FB_ProgramError | p_stLastErrorData | Property |  |
| FB_Base | p_sInstancePath | Property |  |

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
