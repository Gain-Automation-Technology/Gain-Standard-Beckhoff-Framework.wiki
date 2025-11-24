
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/PackMLManagement/PackMLStatusManager/FB_PackML_StatusManager.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/PackMLManagement/PackMLStatusManager/FB_PackML_StatusManager.TcPOU)


# FB_PackML_StatusManager (FUNCTION_BLOCK)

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
    class FB_PackML_StatusManager {
        +m_AddChild()
        +m_Main()
        +p_bStaEnabled
        +p_itfStatusManager
        +p_sInstancePath : FB_Base
        +q_astPackML_status : ARRAY[1..Param_packML.c_nMaxNrOfChildren] OF ST_PackML_Status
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
| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_astPackML_status` | `ARRAY[1..Param_packML.c_nMaxNrOfChildren] OF ST_PackML_Status` | Array with PackML statusses per FB_PackML |



## Properties
| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bStaEnabled` | `BOOL` | FB_PackML_StatusManager |  |
| `p_itfStatusManager` | `ITF_PackML_StatusManager` | FB_PackML_StatusManager |  |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods
<details>
<summary><strong>m_AddChild</strong> → BOOL</summary>

Add child
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfChild` | `ITF_PackML_Child` | INPUT |  |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
