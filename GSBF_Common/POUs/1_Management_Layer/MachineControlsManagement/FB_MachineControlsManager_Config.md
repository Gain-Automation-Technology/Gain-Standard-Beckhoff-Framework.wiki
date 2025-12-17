
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/_Config/FB_MachineControlsManager_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/_Config/FB_MachineControlsManager_Config.TcPOU)


# FB_MachineControlsManager_Config (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_MachineControlsManager_Config {
        +p_aItfDiBtnStart : ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStartButtons] OF ITF_DigitalInput_Config
        +p_aItfDiBtnStop : ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStopButtons] OF ITF_DigitalInput_Config
        +p_itfDoStartButtonLight : ITF_DigitalOutput_Config
        +p_itfDoStopButtonLight : ITF_DigitalOutput_Config
        +p_itfStackLight : ITF_StackLight_Config
        +p_tmStartButtonLight_FlashTime : TIME
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main() [FB_Base]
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
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_aItfDiBtnStart` | `ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStartButtons] OF ITF_DigitalInput_Config` |  | Get/Set configuration |
| `p_aItfDiBtnStop` | `ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStopButtons] OF ITF_DigitalInput_Config` |  | Get/Set configuration |
| `p_itfDoStartButtonLight` | `ITF_DigitalOutput_Config` |  | Get/Set configuration |
| `p_itfDoStopButtonLight` | `ITF_DigitalOutput_Config` |  | Get/Set configuration |
| `p_itfStackLight` | `ITF_StackLight_Config` |  | Get/Set configuration |
| `p_tmStartButtonLight_FlashTime` | `TIME` |  | Get/Set configuration |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods
<details>
<summary><strong>m_Main <em>(inherited from <a href="GSBF_Common/POUs/5_Auxiliary/Base/FB_Base">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
