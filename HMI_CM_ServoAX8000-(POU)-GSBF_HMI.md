
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/POUs/4_Control_Modules/HMI_CM_Servo/HMI_CM_ServoAX8000.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/4_Control_Modules/HMI_CM_Servo/HMI_CM_ServoAX8000.TcPOU)

# HMI_CM_ServoAX8000 (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Locals](#locals)- [Methods](#methods)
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

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_eCfgMoveAbs` | `E_HMI_CM_SERVO_MoveAbsMode_Direction` | Used move function to move to a requested position |



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_itfCM_Servo` | `ITF_CM_ServoAX8000` | Servo interface |
| `s_bBrakeOverrideState` | `BOOL` |  |
| `s_bStaError` | `BOOL` |  |
| `s_fbBtnForwardFast` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) | (++) bit 0 move large offset forward |
| `s_fbBtnForwardSlow` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) | ( +) bit 1 move small offset forward |
| `s_fbBtnReverseFast` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) | (--) bit 2 move large offset reverse |
| `s_fbBtnReverseSlow` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) | ( -) bit 3 move small offset reverse |
| `s_fbBtnStop` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) | bit 6 Stop moving to requested position |
| `s_fbBtnMoveToPos` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) | bit 7 Start move to requested position |
| `s_fbBtnBrakeToggle` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) | bit 8 Brake control, toggle brake |
| `s_fbBtnReferenceStart` | [FB_HmiButton](FB_HmiButton-%28POU%29-GSBF_HMI) | bit 9 reference drive, start reference run |
| `s_stHmiParameters` | [ST_HMI_CM_Servo_Parameters](ST_HMI_CM_Servo_Parameters-%28DUT%29-GSBF_HMI) | Hmi parameters |
| `s_stHmiValues` | [ST_HMI_CM_Servo_Values](ST_HMI_CM_Servo_Values-%28DUT%29-GSBF_HMI) | Hmi values |



## Methods

<details>
<summary><strong>m_HmiUpdateStates</strong></summary>

Hmi update states
</details>
