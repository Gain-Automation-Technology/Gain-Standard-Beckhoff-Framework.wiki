
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Hardware/FB_CM_MotorDol_Hardware.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Hardware/FB_CM_MotorDol_Hardware.TcPOU)


# FB_CM_MotorDol_Hardware (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_CM_MotorDol_Hardware {
        +p_itfFbForward : ITF_DigitalInput
        +p_itfFbReverse : ITF_DigitalInput
        +p_itfForward : ITF_DigitalOutput
        +p_itfReverse : ITF_DigitalOutput
        +p_itfStart : ITF_DigitalOutput
        +p_itfThThermOk : ITF_DigitalInput
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main() [FB_Base]
    }

    class FB_Base {
    }

    FB_CM_MotorDol_Hardware --|> FB_Base : extends

    class ITF_CM_MotorDol_Hardware {
        <<interface>>
    }

    FB_CM_MotorDol_Hardware ..|> ITF_CM_MotorDol_Hardware : implements
```












## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfFbForward` | `ITF_DigitalInput` |  | Get/Set hardware interface |
| `p_itfFbReverse` | `ITF_DigitalInput` |  | Get/Set hardware interface |
| `p_itfForward` | `ITF_DigitalOutput` |  | Get/Set hardware interface |
| `p_itfReverse` | `ITF_DigitalOutput` |  | Get/Set hardware interface |
| `p_itfStart` | `ITF_DigitalOutput` |  | Get/Set hardware interface |
| `p_itfThThermOk` | `ITF_DigitalInput` |  | Get/Set hardware interface |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
