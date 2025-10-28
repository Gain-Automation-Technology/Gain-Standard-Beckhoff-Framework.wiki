

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# F_ProgramError_Set (FUNCTION)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/ProgramError/F_ProgramError_Set.TcPOU](GBL/POUs/1_Management_Layer/AlarmManagement/ProgramError/F_ProgramError_Set.TcPOU)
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




