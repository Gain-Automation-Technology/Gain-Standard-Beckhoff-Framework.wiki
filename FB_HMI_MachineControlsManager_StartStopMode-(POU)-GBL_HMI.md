

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL_HMI-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL_HMI Library</a>
	<a href="POUs-GBL_HMI.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL_HMI)</a>
</div>

# FB_HMI_MachineControlsManager_StartStopMode (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/1_Management_Layer/MachineControlsManagement/FB_HMI_MachineControlsManager_StartStopMode.TcPOU](GBL_HMI/POUs/1_Management_Layer/MachineControlsManagement/FB_HMI_MachineControlsManager_StartStopMode.TcPOU)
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
    }

    class FB_HMI_Base {
    }

    FB_HMI_MachineControlsManager_StartStopMode --|> FB_HMI_Base : extends
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_HMI_MachineControlsManager_StartStopMode | m_HmiControl | Method | Process inputs from HMI (e.g., buttons). If applicable, apply limitations and conversion to local variables. |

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
