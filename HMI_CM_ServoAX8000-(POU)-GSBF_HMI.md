
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/POUs/4_Control_Modules/HMI_CM_Servo/HMI_CM_ServoAX8000.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/4_Control_Modules/HMI_CM_Servo/HMI_CM_ServoAX8000.TcPOU)


# HMI_CM_ServoAX8000 (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class HMI_CM_ServoAX8000 {
        +i_eCfgMoveAbs : E_HMI_CM_SERVO_MoveAbsMode_Direction
        +m_HmiUpdateStates()
    }

    class FB_HMI_Base {
    }

    HMI_CM_ServoAX8000 --|> FB_HMI_Base : extends
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_eCfgMoveAbs` | `` |  | Used move function to move to a requested position |
| `i_itfModule` | `` | FB_HMI_Base | Interface of the linked CM, EM, unit or other function which has ITF_Hmi_ModuleBase implemented |










## Methods
<details>
<summary><strong>m_HmiUpdateStates</strong></summary>

Hmi update states
</details>
