
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/PushButtonControl/_Config/FB_MachineControlsManager_PushButtonControls_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/PushButtonControl/_Config/FB_MachineControlsManager_PushButtonControls_Config.TcPOU)


# FB_MachineControlsManager_PushButtonControls_Config (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_MachineControlsManager_PushButtonControls_Config {
        +p_itfDiBtnStart : itf_DigitalInput_Config
        +p_itfDiBtnStop : itf_DigitalInput_Config
        +p_itfDoStartButtonLight : itf_DigitalOutput_Config
        +p_itfDoStopButtonLight : itf_DigitalOutput_Config
        +p_tmStartButtonLight_FlashTime : TIME
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main() [FB_Base]
    }

    class FB_BaseExt_Config {
    }

    FB_MachineControlsManager_PushButtonControls_Config --|> FB_BaseExt_Config : extends

    class ITF_FB_MachineControlsManager_PushButtonControls_Config {
        <<interface>>
    }

    FB_MachineControlsManager_PushButtonControls_Config ..|> ITF_FB_MachineControlsManager_PushButtonControls_Config : implements
```












## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfDiBtnStart` | `itf_DigitalInput_Config` |  | Get/Set configuration |
| `p_itfDiBtnStop` | `itf_DigitalInput_Config` |  | Get/Set configuration |
| `p_itfDoStartButtonLight` | `itf_DigitalOutput_Config` |  | Get/Set configuration |
| `p_itfDoStopButtonLight` | `itf_DigitalOutput_Config` |  | Get/Set configuration |
| `p_tmStartButtonLight_FlashTime` | `TIME` |  | Get/Set configuration |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
