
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
        +q_bReqReset : BOOL
        +m_HmiControl()
    }

    class FB_HMI_Base {
    }

    FB_HMI_MachineControlsManager_StartStopMode --|> FB_HMI_Base : extends
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_itfModule` | `` | FB_HMI_Base | Interface of the linked CM, EM, unit or other function which has ITF_Hmi_ModuleBase implemented |




## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_bReqReset` | `BOOL` |  |  |






## Methods
<details>
<summary><strong>m_HmiControl</strong></summary>

Process inputs from HMI (e.g., buttons). If applicable, apply limitations and conversion to local variables.
</details>
