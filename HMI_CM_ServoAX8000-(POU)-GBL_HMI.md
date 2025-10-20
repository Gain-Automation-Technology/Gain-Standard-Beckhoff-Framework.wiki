
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL_HMI Library</a>
</div>

# HMI_CM_ServoAX8000 (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/4_Control_Modules/HMI_CM_Servo/HMI_CM_ServoAX8000.TcPOU](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/4_Control_Modules/HMI_CM_Servo/HMI_CM_ServoAX8000.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)
- [Methods](#methods)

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
| `i_eCfgMoveAbs` |`E_HMI_CM_SERVO_MoveAbsMode_Direction`| `E_HMI_CM_SERVO_MoveAbsMode_Direction.MoveToModuloPosShortestWay` | Used move function to move to a requested position |


## Methods

<details>
<summary><strong>m_HmiUpdateStates</strong></summary>

Hmi update states

</details>

