
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/_Config/FB_MachineControlsManager_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/_Config/FB_MachineControlsManager_Config.TcPOU)


# FB_MachineControlsManager_Config (FUNCTION_BLOCK)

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
    class FB_MachineControlsManager_Config {
        +m_Main() : FB_Base
        +p_aItfDiBtnStart
        +p_aItfDiBtnStop
        +p_itfDoStartButtonLight
        +p_itfDoStopButtonLight
        +p_itfStackLight
        +p_tmStartButtonLight_FlashTime
        +p_sInstancePath : FB_Base
    }

    class FB_BaseExt_Config {
    }

    FB_MachineControlsManager_Config --|> FB_BaseExt_Config : extends

    class ITF_MachineControlsManager_Config {
        <<interface>>
    }

    FB_MachineControlsManager_Config ..|> ITF_MachineControlsManager_Config : implements
```










## Properties
| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_aItfDiBtnStart` | `ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStartButtons] OF ITF_DigitalInput_Config` | FB_MachineControlsManager_Config | Get/Set configuration |
| `p_aItfDiBtnStop` | `ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStopButtons] OF ITF_DigitalInput_Config` | FB_MachineControlsManager_Config | Get/Set configuration |
| `p_itfDoStartButtonLight` | `ITF_DigitalOutput_Config` | FB_MachineControlsManager_Config | Get/Set configuration |
| `p_itfDoStopButtonLight` | `ITF_DigitalOutput_Config` | FB_MachineControlsManager_Config | Get/Set configuration |
| `p_itfStackLight` | `ITF_StackLight_Config` | FB_MachineControlsManager_Config | Get/Set configuration |
| `p_tmStartButtonLight_FlashTime` | `TIME` | FB_MachineControlsManager_Config | Get/Set configuration |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
