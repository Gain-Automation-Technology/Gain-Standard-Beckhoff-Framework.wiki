# FB_HMI_MachineControlsManager_StartStopMode (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/1_Management_Layer/MachineControlsManagement/FB_HMI_MachineControlsManager_StartStopMode.TcPOU](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/1_Management_Layer/MachineControlsManagement/FB_HMI_MachineControlsManager_StartStopMode.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Outputs](#outputs)
- [Locals](#locals)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_HMI_MachineControlsManager_StartStopMode {
        +q_bReqReset: BOOL
        +m_HmiControl()
        +m_AddHmi(): BOOL
    }

    class FB_HMI_Base {
    }

    FB_HMI_MachineControlsManager_StartStopMode --|> FB_HMI_Base : extends
```

## Relationships

### Inheritance/Extension

- Extends: `FB_HMI_Base`
### Interfaces/Implements

- Implements: —


## 🔗 Related Components

This component uses the following components:

- `FB_HmiButton`
- `ITF_MachineControlsManager`

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bReqReset` |`BOOL`| `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfUnMachine` |`ITF_MachineControlsManager`| `` | Upgraded Interface |
| `s_fbBtnReqStart` |`FB_HmiButton`| `` |  |
| `s_fbBtnReqStop` |`FB_HmiButton`| `` |  |
| `s_fbBtnReqReset` |`FB_HmiButton`| `` |  |
| `s_fbBtnReqManual` |`FB_HmiButton`| `` |  |
| `s_fbBtnReqProduction` |`FB_HmiButton`| `` |  |


## Methods

<details>
<summary><strong>m_HmiControl</strong></summary>

Process inputs from HMI (e.g., buttons). If applicable, apply limitations and conversion to local variables.

</details>

