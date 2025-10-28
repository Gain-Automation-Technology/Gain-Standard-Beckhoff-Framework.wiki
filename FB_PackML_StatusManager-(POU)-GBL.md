

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_PackML_StatusManager (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/PackMLManagement/PackMLStatusManager/FB_PackML_StatusManager.TcPOU](GBL/POUs/1_Management_Layer/PackMLManagement/PackMLStatusManager/FB_PackML_StatusManager.TcPOU)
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

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_PackML_StatusManager | m_AddChild | Method | Add child |
| FB_PackML_StatusManager | m_Main | Method | Main method of the FB |
| FB_PackML_StatusManager | p_bStaEnabled | Property |  |
| FB_PackML_StatusManager | p_itfStatusManager | Property |  |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_astPackML_status` | `ARRAY[1..Param_packML.c_nMaxNrOfChildren] OF ST_PackML_Status` | `` | Array with PackML statusses per FB_PackML |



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
