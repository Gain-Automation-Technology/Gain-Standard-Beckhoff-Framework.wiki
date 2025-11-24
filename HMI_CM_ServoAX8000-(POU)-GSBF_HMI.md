
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/POUs/4_Control_Modules/HMI_CM_Servo/HMI_CM_ServoAX8000.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/4_Control_Modules/HMI_CM_Servo/HMI_CM_ServoAX8000.TcPOU)


# HMI_CM_ServoAX8000 (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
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





## Inputs
| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_eCfgMoveAbs` | `E_HMI_CM_SERVO_MoveAbsMode_Direction` | Used move function to move to a requested position |






## Methods
<details>
<summary><strong>m_HmiUpdateStates</strong></summary>

Hmi update states
</details>
