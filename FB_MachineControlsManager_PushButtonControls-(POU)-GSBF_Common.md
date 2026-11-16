
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/PushButtonControl/FB_MachineControlsManager_PushButtonControls.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/PushButtonControl/FB_MachineControlsManager_PushButtonControls.TcPOU)


# FB_MachineControlsManager_PushButtonControls (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_MachineControlsManager_PushButtonControls {
        +i_itfMachineControl : ITF_MachineControlsManager
        +p_itfConfig : ITF_FB_MachineControlsManager_PushButtonControls_Config
        +p_itfHardware : ITF_FB_MachineControlsManager_PushButtonControls_Hardware
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main()
    }

    class FB_BaseExt {
    }

    FB_MachineControlsManager_PushButtonControls --|> FB_BaseExt : extends
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_itfMachineControl` | `ITF_MachineControlsManager` |  | Machine control interface |











## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfConfig` | `ITF_FB_MachineControlsManager_PushButtonControls_Config` |  | Gets the interface to the configuration |
| `p_itfHardware` | `ITF_FB_MachineControlsManager_PushButtonControls_Hardware` |  | Gets the interface to the hardware |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
