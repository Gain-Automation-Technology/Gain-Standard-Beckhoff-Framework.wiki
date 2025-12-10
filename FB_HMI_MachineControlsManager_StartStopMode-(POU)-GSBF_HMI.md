
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/POUs/1_Management_Layer/MachineControlsManagement/FB_HMI_MachineControlsManager_StartStopMode.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/1_Management_Layer/MachineControlsManagement/FB_HMI_MachineControlsManager_StartStopMode.TcPOU)


# FB_HMI_MachineControlsManager_StartStopMode (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Methods](#methods)

HMI project base. 
With the following base functionality:
	- Start button
	- Stop button
	- Reset button
	- Mode production button
	- Mode manual button

## Class Diagram
```mermaid
classDiagram
    class FB_HMI_MachineControlsManager_StartStopMode {
        +i_itfMachineControl : ITF_MachineControlsManager
        +q_bReqReset : BOOL
        +m_Main()
    }

    class FB_Base {
    }

    FB_HMI_MachineControlsManager_StartStopMode --|> FB_Base : extends
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_itfMachineControl` | `ITF_MachineControlsManager` |  | Upgraded Interface |




## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_bReqReset` | `BOOL` |  |  |






## Methods
<details>
<summary><strong>m_Main</strong></summary>

Auto-generated description for Main.
</details>
