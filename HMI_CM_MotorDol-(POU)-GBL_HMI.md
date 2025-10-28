

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL_HMI-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL_HMI Library</a>
	<a href="POUs-GBL_HMI.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL_HMI)</a>
</div>

# HMI_CM_MotorDol (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol/HMI_CM_MotorDol.TcPOU](GBL_HMI/POUs/4_Control_Modules/HMI_CM_MotorDol/HMI_CM_MotorDol.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class HMI_CM_MotorDol {
        +m_HmiControl()
        +m_HmiUpdateStates()
    }

    class FB_HMI_Base {
    }

    HMI_CM_MotorDol --|> FB_HMI_Base : extends
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| HMI_CM_MotorDol | m_HmiControl | Method | Hmi control |
| HMI_CM_MotorDol | m_HmiUpdateStates | Method | Hmi update states |

## Relationships

### Inheritance/Extension

- Extends: `FB_HMI_Base`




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
