
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/POUs/4_Control_Modules/HMI_CM_Servo/HMI_CM_Servo.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/4_Control_Modules/HMI_CM_Servo/HMI_CM_Servo.TcPOU)


# HMI_CM_Servo (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Internal Variables](#internal-variables)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class HMI_CM_Servo {
        +i_itfCM_Servo : ITF_CM_Servo_Base
        +i_eCfgMoveAbs : E_HMI_CM_SERVO_MoveAbsMode_Direction
        +i_eCfgHomingOptions : ST_HomingOptions
        +i_eHomingMode : MC_HomingMode
        +i_bReqEnableHmiControls : BOOL [HMI_CM_Base]
        +p_bEnableHmiControls : BOOL [HMI_CM_Base]
        +m_Main() [HMI_CM_Base]
    }

    class HMI_CM_Base {
    }

    HMI_CM_Servo --|> HMI_CM_Base : extends
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_itfCM_Servo` | `ITF_CM_Servo_Base` |  |  |
| `i_eCfgMoveAbs` | `E_HMI_CM_SERVO_MoveAbsMode_Direction` |  | Used move function to move to a requested position |
| `i_eCfgHomingOptions` | `ST_HomingOptions` |  | Homing options to use at manual reference run |
| `i_eHomingMode` | `MC_HomingMode` |  | Homing mode to use at manual reference run |
| `i_bReqEnableHmiControls` | `BOOL` | HMI_CM_Base | Enable control by Hmi (Manual mode active) |










## HMI Connections
| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_bBrakeOverrideState` | `BOOL` |  |
| `s_bStaError` | `BOOL` |  |
| `s_fbBtnEnable` | `FB_HmiButton` | (++) bit 0 move large offset forward |
| `s_fbBtnDisable` | `FB_HmiButton` | ( +) bit 1 move small offset forward |
| `s_fbBtnForwardFast` | `FB_HmiButton` | (++) bit 0 move large offset forward |
| `s_fbBtnForwardSlow` | `FB_HmiButton` | ( +) bit 1 move small offset forward |
| `s_fbBtnReverseFast` | `FB_HmiButton` | (--) bit 2 move large offset reverse |
| `s_fbBtnReverseSlow` | `FB_HmiButton` | ( -) bit 3 move small offset reverse |
| `s_fbBtnStop` | `FB_HmiButton` | bit 6 Stop moving to requested position |
| `s_fbBtnMoveToPos` | `FB_HmiButton` | bit 7 Start move to requested position |
| `s_fbBtnBrakeToggle` | `FB_HmiButton` | bit 8 Brake control, toggle brake |
| `s_fbBtnReferenceStart` | `FB_HmiButton` | bit 9 reference drive, start reference run |
| `s_stHmiParameters` | `ST_HMI_CM_Servo_Parameters` | Hmi parameters |
| `s_stHmiValues` | `ST_HMI_CM_Servo_Values` | Hmi values |

## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bEnableHmiControls` | `BOOL` | HMI_CM_Base | Manual control by hmi is enabled |

## Methods
<details>
<summary><strong>m_Main <em>(inherited from <a href="HMI_CM_Base-%28POU%29-GSBF_HMI">HMI_CM_Base</a>)</em></strong></summary>

Main method of the FB
</details>
