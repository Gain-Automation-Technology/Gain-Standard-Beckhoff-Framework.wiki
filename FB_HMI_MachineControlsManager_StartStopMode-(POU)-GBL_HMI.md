
<div style="margin-bottom: 12px;">
	<a href="GBL_HMI-library" style="text-decoration:none;">⬅️ Back to GBL_HMI Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/1_Management_Layer/MachineControlsManagement/FB_HMI_MachineControlsManager_StartStopMode.TcPOU](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/1_Management_Layer/MachineControlsManagement/FB_HMI_MachineControlsManager_StartStopMode.TcPOU)

# FB_HMI_MachineControlsManager_StartStopMode (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Outputs](#outputs)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_HMI_MachineControlsManager_StartStopMode {
        +m_HmiControl()
        +q_bReqReset : BOOL
        +s_itfUnMachine : ITF_MachineControlsManager
        +s_fbBtnReqStart : FB_HmiButton
        +s_fbBtnReqStop : FB_HmiButton
        +s_fbBtnReqReset : FB_HmiButton
        +s_fbBtnReqManual : FB_HmiButton
        +s_fbBtnReqProduction : FB_HmiButton
    }

    class FB_HMI_Base {
    }

    FB_HMI_MachineControlsManager_StartStopMode --|> FB_HMI_Base : extends
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_HmiControl | Method |  | FB_HMI_MachineControlsManager_StartStopMode | Process inputs from HMI (e.g., buttons). If applicable, apply limitations and conversion to local variables. |
| q_bReqReset | Output | BOOL | FB_HMI_MachineControlsManager_StartStopMode |  |

## Relationships

### Inheritance/Extension

- Extends: `FB_HMI_Base`

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bReqReset` | `BOOL` | `` |  |



## Methods

<details>
<summary><strong>m_HmiControl</strong></summary>

Process inputs from HMI (e.g., buttons). If applicable, apply limitations and conversion to local variables.
</details>
