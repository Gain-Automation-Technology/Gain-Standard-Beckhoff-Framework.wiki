
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/PackMLManagement/PackMLStatusManager/FB_PackML_StatusManager.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/PackMLManagement/PackMLStatusManager/FB_PackML_StatusManager.TcPOU)


# FB_PackML_StatusManager (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Outputs](#outputs)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_PackML_StatusManager {
        +q_astPackML_status : ARRAY[1..Param_packML.c_nMaxNrOfChildren] OF ST_PackML_Status
        +p_bStaEnabled : BOOL
        +p_itfStatusManager : ITF_PackML_StatusManager
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_AddChild() : BOOL
        +m_Main()
    }

    class FB_Base {
    }

    FB_PackML_StatusManager --|> FB_Base : extends

    class ITF_PackML_StatusManager {
        <<interface>>
    }

    FB_PackML_StatusManager ..|> ITF_PackML_StatusManager : implements
```





## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_astPackML_status` | `ARRAY[1..Param_packML.c_nMaxNrOfChildren] OF ST_PackML_Status` |  | Array with PackML statusses per FB_PackML |







## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bStaEnabled` | `BOOL` |  | PackML enabled status. |
| `p_itfStatusManager` | `ITF_PackML_StatusManager` |  | PackML status manager interface. |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_AddChild</strong> → BOOL</summary>

Auto-generated description for AddChild (returns BOOL).
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfChild` | `ITF_PackML_Child` | INPUT | Child interface |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
