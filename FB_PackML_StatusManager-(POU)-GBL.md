
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/PackMLManagement/PackMLStatusManager/FB_PackML_StatusManager.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/PackMLManagement/PackMLStatusManager/FB_PackML_StatusManager.TcPOU)

# FB_PackML_StatusManager (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Outputs](#outputs)- [Methods](#methods)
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
        +s_aitfPackMLinterface_List : ARRAY[1..Param_packML.c_nMaxNrOfChildren] OF ITF_PackML_Child
    }

    class FB_Base {
    }

    FB_PackML_StatusManager --|> FB_Base : extends

    class ITF_PackML_StatusManager {
        <<interface>>
    }

    FB_PackML_StatusManager ..|> ITF_PackML_StatusManager : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_AddChild | Method | BOOL | FB_PackML_StatusManager | Add child |
| m_Main | Method |  | FB_PackML_StatusManager | Main method of the FB |
| [q_astPackML_status](ST_PackML_Status-%28DUT%29-GBL) | Output | ARRAY[1..Param_packML.c_nMaxNrOfChildren] OF ST_PackML_Status | FB_PackML_StatusManager | Array with PackML statusses per FB_PackML |
| p_bStaEnabled | Property | BOOL | FB_PackML_StatusManager |  |
| [p_itfStatusManager](ITF_PackML_StatusManager-%28ITF%29-GBL) | Property | ITF_PackML_StatusManager | FB_PackML_StatusManager |  |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_astPackML_status` | [ARRAY[1..Param_packML.c_nMaxNrOfChildren] OF ST_PackML_Status](ST_PackML_Status-%28DUT%29-GBL) | `` | Array with PackML statusses per FB_PackML |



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
