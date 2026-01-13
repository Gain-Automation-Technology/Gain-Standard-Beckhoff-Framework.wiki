
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_Hardware/FB_CM_MotorVFD_Hardware.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_Hardware/FB_CM_MotorVFD_Hardware.TcPOU)


# FB_CM_MotorVFD_Hardware (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_CM_MotorVFD_Hardware {
        +p_itfActCurrent : ITF_AnalogInput
        +p_itfActSpeed : ITF_AnalogInput
        +p_itfDirection : ITF_DigitalOutput
        +p_itfDriveOverload : ITF_DigitalInput
        +p_itfReady : ITF_DigitalInput
        +p_itfReset : ITF_DigitalOutput
        +p_itfRun : ITF_DigitalOutput
        +p_itfSetSpeed : ITF_AnalogOutput
        +p_itfThThermOk : ITF_DigitalInput
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main() [FB_Base]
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
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfActCurrent` | `ITF_AnalogInput` |  | Actual current input interface. |
| `p_itfActSpeed` | `ITF_AnalogInput` |  | Actual speed input interface. |
| `p_itfDirection` | `ITF_DigitalOutput` |  | Get/Set hardware interface |
| `p_itfDriveOverload` | `ITF_DigitalInput` |  | Drive overload input interface. |
| `p_itfReady` | `ITF_DigitalInput` |  | Drive ready input interface. |
| `p_itfReset` | `ITF_DigitalOutput` |  | Drive reset output interface. |
| `p_itfRun` | `ITF_DigitalOutput` |  | Get/Set hardware interface |
| `p_itfSetSpeed` | `ITF_AnalogOutput` |  | Speed setpoint output interface. |
| `p_itfThThermOk` | `ITF_DigitalInput` |  | Get/Set hardware interface |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
