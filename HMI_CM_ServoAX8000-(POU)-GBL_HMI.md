
<div style="margin-bottom: 12px;">
	<a href="GBL_HMI-library" style="text-decoration:none;">⬅️ Back to GBL_HMI Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/4_Control_Modules/HMI_CM_Servo/HMI_CM_ServoAX8000.TcPOU](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/4_Control_Modules/HMI_CM_Servo/HMI_CM_ServoAX8000.TcPOU)

# HMI_CM_ServoAX8000 (FUNCTION_BLOCK)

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
        +s_itfCM_Servo : ITF_CM_ServoAX8000
        +s_bBrakeOverrideState : BOOL
        +s_bStaError : BOOL
        +s_fbBtnForwardFast : FB_HmiButton
        +s_fbBtnForwardSlow : FB_HmiButton
        +s_fbBtnReverseFast : FB_HmiButton
        +s_fbBtnReverseSlow : FB_HmiButton
        +s_fbBtnStop : FB_HmiButton
        +s_fbBtnMoveToPos : FB_HmiButton
        +s_fbBtnBrakeToggle : FB_HmiButton
        +s_fbBtnReferenceStart : FB_HmiButton
        +s_stHmiParameters : ST_HMI_CM_Servo_Parameters
        +s_stHmiValues : ST_HMI_CM_Servo_Values
    }

    class FB_HMI_Base {
    }

    HMI_CM_ServoAX8000 --|> FB_HMI_Base : extends
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_eCfgMoveAbs | Input | E_HMI_CM_SERVO_MoveAbsMode_Direction | HMI_CM_ServoAX8000 | Used move function to move to a requested position |
| m_HmiUpdateStates | Method |  | HMI_CM_ServoAX8000 | Hmi update states |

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
