
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL_HMI Library</a>
</div>

# HMI_CM_Valve (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/4_Control_Modules/HMI_CM_Valve/HMI_CM_Valve.TcPOU](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/4_Control_Modules/HMI_CM_Valve/HMI_CM_Valve.TcPOU)


## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class HMI_CM_Valve {
        +m_HmiControl()
        +m_HmiUpdateStates()
    }

    class FB_HMI_Base {
    }

    HMI_CM_Valve --|> FB_HMI_Base : extends
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| HMI_CM_Valve | m_HmiControl | Method | Hmi control |
| HMI_CM_Valve | m_HmiUpdateStates | Method | Hmi update states |

## Relationships

### Inheritance/Extension

- Extends: `FB_HMI_Base`
### Interfaces/Implements

- Implements: —



## Methods

<details>
<summary><strong>m_HmiControl</strong></summary>

Hmi control

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bAlwControl` | `BOOL` | INPUT |  |

</details>

<details>
<summary><strong>m_HmiUpdateStates</strong></summary>

Hmi update states

</details>

