
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/AlarmManagement/ProgramError/FB_ProgramError.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/AlarmManagement/ProgramError/FB_ProgramError.TcPOU)


# FB_ProgramError (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_ProgramError {
        +i_bReqReset : BOOL
        +q_bStaError : BOOL
        +q_bStaArrayFull : BOOL
        +p_bStaError : BOOL
        +p_stLastErrorData : ST_ProgramError
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_CmdReset()
        +m_CmdSet()
        +m_Main()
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
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bReqReset` | `BOOL` |  | Reset all program errors on rising edge |




## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_bStaError` | `BOOL` |  | One or more program errors are active |
| `q_bStaArrayFull` | `BOOL` |  | Maximum number of program errors has been exceeded, no more errors are logged |







## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bStaError` | `BOOL` |  | If true, the alarm is active. |
| `p_stLastErrorData` | `ST_ProgramError` |  | Data of the last program error |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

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
| `i_sInstancePath` | `T_MaxString` | INPUT | Instance path |
| `i_sMsgVar1` | `T_MaxString` | INPUT | 1th aditional alarm variable/text |
| `i_sMsgVar2` | `T_MaxString` | INPUT | 2nd aditional alarm variable/text |
| `i_sMsgVar3` | `T_MaxString` | INPUT | 3rd aditional alarm variable/text |
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
