

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL_HMI-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL_HMI Library</a>
	<a href="POUs-GBL_HMI.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL_HMI)</a>
</div>

# HMI_CM_ServoAX8000 (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/4_Control_Modules/HMI_CM_Servo/HMI_CM_ServoAX8000.TcPOU](GBL_HMI/POUs/4_Control_Modules/HMI_CM_Servo/HMI_CM_ServoAX8000.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class HMI_CM_ServoAX8000 {
        +m_HmiUpdateStates()
        +i_eCfgMoveAbs : E_HMI_CM_SERVO_MoveAbsMode_Direction
    }

    class FB_HMI_Base {
    }

    HMI_CM_ServoAX8000 --|> FB_HMI_Base : extends
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| HMI_CM_ServoAX8000 | m_HmiUpdateStates | Method | Hmi update states |

## Relationships

### Inheritance/Extension

- Extends: `FB_HMI_Base`
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_eCfgMoveAbs` | `E_HMI_CM_SERVO_MoveAbsMode_Direction` | `E_HMI_CM_SERVO_MoveAbsMode_Direction.MoveToModuloPosShortestWay` | Used move function to move to a requested position |




## Methods

<details>
<summary><strong>m_HmiUpdateStates</strong></summary>

Hmi update states
</details>
