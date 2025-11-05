
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/MachineControlsManagement/FB_MachineControlsManager.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/MachineControlsManagement/FB_MachineControlsManager.TcPOU)

# FB_MachineControlsManager (FUNCTION_BLOCK)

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
        +s_itfConfig : ITF_MachineControlsManager_Config
        +s_fbConfig : FB_MachineControlsManager_Config
        +s_itfStatistics : ITF_BaseExt_Statistics
        +s_fbStatistics : FB_BaseExt_Statistics
        +s_bReqStartFromItf : BOOL
        +s_bReqStopFromItf : BOOL
        +s_eReqModeFromItf : E_PackML_Mode
        +s_itfHmi : ITF_Hmi_Base
        +s_afbDiBtnStart : ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStartButtons] OF FB_DigitalInput
        +s_afbDiBtnStop : ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStopButtons] OF FB_DigitalInput
        +s_fbDoStartButtonLight : FB_DigitalOutput
        +s_fbDoStopButtonLight : FB_DigitalOutput
        +s_fbStackLight : FB_StackLights
        +s_bReqStart : BOOL
        +s_bReqStop : BOOL
        +s_nIndex : INT
        +s_osrReqStart : R_TRIG
        +s_osrReqStop : R_TRIG
        +s_eReqModeFromHmiPrev : E_PackML_Mode
        +s_nCfgNrOfUsedUnits : INT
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

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| [i_astPackML_Status](ST_PackML_Status-%28DUT%29-GBL) | Input | ARRAY[1..Param_Machine.c_nMaxNrOfUnits] OF ST_PackML_Status | FB_MachineControlsManager |  |
| i_bStaDownStream_NotRunning | Input | BOOL | FB_MachineControlsManager | Status needed to control the stack-light |
| i_bStaLowOnMaterials | Input | BOOL | FB_MachineControlsManager | Status needed to control the stack-light |
| i_bStaUpStream_NotRunning | Input | BOOL | FB_MachineControlsManager | Status needed to control the stack-light |
| [i_eCfgCtrlType](E_MachineControlsManager_Type-%28DUT%29-GBL) | Input | E_MachineControlsManager_Type | FB_MachineControlsManager | Mode manage type, selection by enum E_ModeManager_Type |
| i_nCfgNrOfUsedUnits | Input | INT | FB_MachineControlsManager |  |
| [i_stStackLightPackML_Status](ST_PackML_Status-%28DUT%29-GBL) | Input | ST_PackML_Status | FB_MachineControlsManager | PackML status to control the stack-light |
| m_AddHmi | Method | BOOL | FB_MachineControlsManager | Method to add HMI |
| m_Main | Method |  | FB_MachineControlsManager | Main method of the Manager. |
| [q_stPackML_Command](ST_PackML_Command-%28DUT%29-GBL) | Output | ST_PackML_Command | FB_MachineControlsManager |  |
| p_bReqStart | Property | BOOL | FB_MachineControlsManager |  |
| p_bReqStop | Property | BOOL | FB_MachineControlsManager |  |
| [p_eActMode](E_PackML_Mode-%28DUT%29-GBL) | Property | E_PackML_Mode | FB_MachineControlsManager |  |
| [p_eActState](E_PackML_State-%28DUT%29-GBL) | Property | E_PackML_State | FB_MachineControlsManager |  |
| [p_eReqMode](E_PackML_Mode-%28DUT%29-GBL) | Property | E_PackML_Mode | FB_MachineControlsManager |  |
| [p_itfConfig](ITF_MachineControlsManager_Config-%28ITF%29-GBL) | Property | ITF_MachineControlsManager_Config | FB_MachineControlsManager | Gets the interface to the configuration |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GBL)
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_eCfgCtrlType` | [E_MachineControlsManager_Type](E_MachineControlsManager_Type-%28DUT%29-GBL) | `` | Mode manage type, selection by enum E_ModeManager_Type |
| `i_astPackML_Status` | [ARRAY[1..Param_Machine.c_nMaxNrOfUnits] OF ST_PackML_Status](ST_PackML_Status-%28DUT%29-GBL) | `` |  |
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
