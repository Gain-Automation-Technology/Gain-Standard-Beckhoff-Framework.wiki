
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/FB_MachineControlsManager.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/FB_MachineControlsManager.TcPOU)


# FB_MachineControlsManager (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
- [Methods](#methods)

Machine controls manager with buttons, light and sound 
Available buttons
- Start
- Stop
Available lights:
- Start button light
- Stop button light
- stack-light red
- stack-light orange
- stack-light blue
- stack-light green
- stack-light white
Available sounds:
- Horn
The functionality of the buttons is depending on the chossen Control Type.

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





## Inputs
| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_eCfgCtrlType` | `E_MachineControlsManager_Type` | Mode manage type, selection by enum E_ModeManager_Type |
| `i_astPackML_Status` | `ARRAY[1..Param_Machine.c_nMaxNrOfUnits] OF ST_PackML_Status` |  |
| `i_nCfgNrOfUsedUnits` | `INT` |  |
| `i_stStackLightPackML_Status` | `ST_PackML_Status` | PackML status to control the stack-light |
| `i_bStaDownStream_NotRunning` | `BOOL` | Status needed to control the stack-light |
| `i_bStaUpStream_NotRunning` | `BOOL` | Status needed to control the stack-light |
| `i_bStaLowOnMaterials` | `BOOL` | Status needed to control the stack-light |


## Outputs
| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_stPackML_Command` | `ST_PackML_Command` |  |



## Properties
| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bReqStart` | `BOOL` | FB_MachineControlsManager |  |
| `p_bReqStop` | `BOOL` | FB_MachineControlsManager |  |
| `p_eActMode` | `E_PackML_Mode` | FB_MachineControlsManager |  |
| `p_eActState` | `E_PackML_State` | FB_MachineControlsManager |  |
| `p_eReqMode` | `E_PackML_Mode` | FB_MachineControlsManager |  |
| `p_itfConfig` | `ITF_MachineControlsManager_Config` | FB_MachineControlsManager | Gets the interface to the configuration |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods
<details>
<summary><strong>m_AddHmi</strong> → BOOL</summary>

Method to add HMI
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfHmi` | `ITF_Hmi_Base` | INPUT | Hmi interface |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the Manager.
</details>
