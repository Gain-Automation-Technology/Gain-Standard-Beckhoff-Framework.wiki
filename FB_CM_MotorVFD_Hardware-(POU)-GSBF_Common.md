
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_Hardware/FB_CM_MotorVFD_Hardware.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_Hardware/FB_CM_MotorVFD_Hardware.TcPOU)


# FB_CM_MotorVFD_Hardware (FUNCTION_BLOCK)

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
    class FB_CM_MotorVFD_Hardware {
        +m_Main() : FB_Base
        +p_itfActCurrent
        +p_itfActSpeed
        +p_itfDirection
        +p_itfDriveOverload
        +p_itfReady
        +p_itfReset
        +p_itfRun
        +p_itfSetSpeed
        +p_itfThThermOk
        +p_sInstancePath : FB_Base
    }

    class FB_Base {
    }

    FB_CM_MotorVFD_Hardware --|> FB_Base : extends

    class ITF_CM_MotorVFD_Hardware {
        <<interface>>
    }

    FB_CM_MotorVFD_Hardware ..|> ITF_CM_MotorVFD_Hardware : implements
```










## Properties
| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfActCurrent` | `ITF_AnalogInput` | FB_CM_MotorVFD_Hardware |  |
| `p_itfActSpeed` | `ITF_AnalogInput` | FB_CM_MotorVFD_Hardware |  |
| `p_itfDirection` | `ITF_DigitalOutput` | FB_CM_MotorVFD_Hardware | Get/Set hardware interface |
| `p_itfDriveOverload` | `ITF_DigitalInput` | FB_CM_MotorVFD_Hardware |  |
| `p_itfReady` | `ITF_DigitalInput` | FB_CM_MotorVFD_Hardware |  |
| `p_itfReset` | `ITF_DigitalOutput` | FB_CM_MotorVFD_Hardware |  |
| `p_itfRun` | `ITF_DigitalOutput` | FB_CM_MotorVFD_Hardware | Get/Set hardware interface |
| `p_itfSetSpeed` | `ITF_AnalogOutput` | FB_CM_MotorVFD_Hardware |  |
| `p_itfThThermOk` | `ITF_DigitalInput` | FB_CM_MotorVFD_Hardware | Get/Set hardware interface |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
