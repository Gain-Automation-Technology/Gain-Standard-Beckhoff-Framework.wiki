
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/AlarmManagement/ProgramError/FB_ProgramError.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/AlarmManagement/ProgramError/FB_ProgramError.TcPOU)


# FB_ProgramError (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
- [Methods](#methods)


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





## Inputs
| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_bReqReset` | `BOOL` | Reset all program errors on rising edge |


## Outputs
| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_bStaError` | `BOOL` | One or more program errors are active |
| `q_bStaArrayFull` | `BOOL` | Maximum number of program errors has been exceeded, no more errors are logged |



## Properties
| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bStaError` | `BOOL` | FB_ProgramError | If true, the alarm is active. |
| `p_stLastErrorData` | `ST_ProgramError` | FB_ProgramError | Data of the last program error |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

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
| `i_sMsgVar1` | `T_MaxString` | INPUT | 1th aditional alarm variable/text |
| `i_sMsgVar2` | `T_MaxString` | INPUT | 2nd aditional alarm variable/text |
| `i_sMsgVar3` | `T_MaxString` | INPUT | 3rd aditional alarm variable/text |
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
