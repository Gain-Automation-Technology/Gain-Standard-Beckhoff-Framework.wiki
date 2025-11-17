
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/POUs/1_Management_Layer/MachineControlsManagement/FB_HMI_MachineControlsManager_StartStopMode.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/1_Management_Layer/MachineControlsManagement/FB_HMI_MachineControlsManager_StartStopMode.TcPOU)

# FB_HMI_MachineControlsManager_StartStopMode (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Outputs](#outputs)- [Locals](#locals)- [Methods](#methods)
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

| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_bReqReset` | `BOOL` |  |


## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_itfUnMachine` | `ITF_MachineControlsManager` | Upgraded Interface |
| `s_fbBtnReqStart` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) |  |
| `s_fbBtnReqStop` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) |  |
| `s_fbBtnReqReset` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) |  |
| `s_fbBtnReqManual` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) |  |
| `s_fbBtnReqProduction` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) |  |



## Methods

<details>
<summary><strong>m_HmiControl</strong></summary>

Process inputs from HMI (e.g., buttons). If applicable, apply limitations and conversion to local variables.
</details>
