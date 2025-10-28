

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_MachineControlsManager (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/MachineControlsManagement/FB_MachineControlsManager.TcPOU](GBL/POUs/1_Management_Layer/MachineControlsManagement/FB_MachineControlsManager.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_MachineControlsManager {
        +m_AddHmi()
        +m_Main()
        +p_bReqStart
        +p_bReqStop
        +p_eActMode
        +p_eActState
        +p_eReqMode
        +p_itfConfig
        +p_sInstancePath : FB_Base
        +i_eCfgCtrlType : E_MachineControlsManager_Type
        +i_astPackML_Status : ARRAY[1..Param_Machine.c_nMaxNrOfUnits] OF ST_PackML_Status
        +i_nCfgNrOfUsedUnits : INT
        +i_stStackLightPackML_Status : ST_PackML_Status
        +i_bStaDownStream_NotRunning : BOOL
        +i_bStaUpStream_NotRunning : BOOL
        +i_bStaLowOnMaterials : BOOL
        +q_stPackML_Command : ST_PackML_Command
    }

    class FB_BaseExt {
    }

    FB_MachineControlsManager --|> FB_BaseExt : extends

    class ITF_MachineControlsManager {
        <<interface>>
    }

    FB_MachineControlsManager ..|> ITF_MachineControlsManager : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_MachineControlsManager | m_AddHmi | Method | Method to add HMI |
| FB_MachineControlsManager | m_Main | Method | Main method of the Manager. |
| FB_MachineControlsManager | p_bReqStart | Property |  |
| FB_MachineControlsManager | p_bReqStop | Property |  |
| FB_MachineControlsManager | p_eActMode | Property |  |
| FB_MachineControlsManager | p_eActState | Property |  |
| FB_MachineControlsManager | p_eReqMode | Property |  |
| FB_MachineControlsManager | p_itfConfig | Property |  |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GBL)
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_eCfgCtrlType` | [E_MachineControlsManager_Type](E_MachineControlsManager_Type-%28DUT%29-GBL) | `` | Mode manage type, selection by enum E_ModeManager_Type |
| `i_astPackML_Status` | `ARRAY[1..Param_Machine.c_nMaxNrOfUnits] OF ST_PackML_Status` | `` |  |
| `i_nCfgNrOfUsedUnits` | `INT` | `` |  |
| `i_stStackLightPackML_Status` | [ST_PackML_Status](ST_PackML_Status-%28DUT%29-GBL) | `` | PackML status to control the stack-light |
| `i_bStaDownStream_NotRunning` | `BOOL` | `` | Status needed to control the stack-light |
| `i_bStaUpStream_NotRunning` | `BOOL` | `` | Status needed to control the stack-light |
| `i_bStaLowOnMaterials` | `BOOL` | `` | Status needed to control the stack-light |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_stPackML_Command` | [ST_PackML_Command](ST_PackML_Command-%28DUT%29-GBL) | `` |  |



## Methods

<details>
<summary><strong>m_AddHmi</strong> → BOOL</summary>

Method to add HMI
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfHmi` | `ITF_Hmi_Base` | INPUT |  |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the Manager.
</details>
