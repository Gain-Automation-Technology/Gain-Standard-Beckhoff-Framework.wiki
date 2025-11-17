
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/PackMLManagement/PackMLStatusManager/FB_PackML_StatusManager.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/PackMLManagement/PackMLStatusManager/FB_PackML_StatusManager.TcPOU)

# FB_PackML_StatusManager (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Outputs](#outputs)- [Locals](#locals)- [Methods](#methods)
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
| [q_astPackML_status](ST_PackML_Status-%28DUT%29-GSBF_Common) | Output | ARRAY[1..Param_packML.c_nMaxNrOfChildren] OF ST_PackML_Status | FB_PackML_StatusManager | Array with PackML statusses per FB_PackML |
| p_bStaEnabled | Property | BOOL | FB_PackML_StatusManager |  |
| [p_itfStatusManager](ITF_PackML_StatusManager-%28ITF%29-GSBF_Common) | Property | ITF_PackML_StatusManager | FB_PackML_StatusManager |  |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GSBF_Common)

## Outputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_astPackML_status` | [ARRAY[1..Param_packML.c_nMaxNrOfChildren] OF ST_PackML_Status](ST_PackML_Status-%28DUT%29-GSBF_Common) | Array with PackML statusses per FB_PackML |


## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_aitfPackMLinterface_List` | [ARRAY[1..Param_packML.c_nMaxNrOfChildren] OF ITF_PackML_Child](ITF_PackML_Child-%28ITF%29-GSBF_Common) |  |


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
