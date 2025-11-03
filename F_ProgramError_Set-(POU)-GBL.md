
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/ProgramError/F_ProgramError_Set.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/AlarmManagement/ProgramError/F_ProgramError_Set.TcPOU)

# F_ProgramError_Set (FUNCTION)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)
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

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_sInstancePath` | `T_MaxString` | `` |  |
| `i_sMsgVar1` | `STRING(150)` | `` | 1th aditional alarm variable/text |
| `i_sMsgVar2` | `STRING(150)` | `` | 2nd aditional alarm variable/text |
| `i_sMsgVar3` | `STRING(150)` | `` | 3rd aditional alarm variable/text |




