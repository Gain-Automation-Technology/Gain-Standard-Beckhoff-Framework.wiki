
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/AlarmManagement/ProgramError/F_ProgramError_Set.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/AlarmManagement/ProgramError/F_ProgramError_Set.TcPOU)


# F_ProgramError_Set (FUNCTION)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
- [Methods](#methods)

Function to set a program error, used throughout the program.

## Class Diagram
```mermaid
classDiagram
    class F_ProgramError_Set {
        +i_sInstancePath : T_MaxString
        +i_sMsgVar1 : STRING(150)
        +i_sMsgVar2 : STRING(150)
        +i_sMsgVar3 : STRING(150)
    }
```





## Inputs
| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_sInstancePath` | `T_MaxString` |  |
| `i_sMsgVar1` | `STRING(150)` | 1th aditional alarm variable/text |
| `i_sMsgVar2` | `STRING(150)` | 2nd aditional alarm variable/text |
| `i_sMsgVar3` | `STRING(150)` | 3rd aditional alarm variable/text |






