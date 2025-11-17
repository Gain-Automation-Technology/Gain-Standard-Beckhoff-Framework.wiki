
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Hardware/FB_CM_MotorDol_Hardware.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Hardware/FB_CM_MotorDol_Hardware.TcPOU)

# FB_CM_MotorDol_Hardware (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)
## Class Diagram

```mermaid
classDiagram
    class FB_CM_MotorDol_Hardware {
        +m_Main() : FB_Base
        +p_itfFbForward
        +p_itfFbReverse
        +p_itfForward
        +p_itfReverse
        +p_itfStart
        +p_itfThThermOk
        +p_sInstancePath : FB_Base
        +s_fbThThermOk : FB_DigitalInput
        +s_fbFbForward : FB_DigitalInput
        +s_fbFbReverse : FB_DigitalInput
        +s_fbStart : FB_DigitalOutput
        +s_fbForward : FB_DigitalOutput
        +s_fbReverse : FB_DigitalOutput
    }

    class FB_Base {
    }

    FB_CM_MotorDol_Hardware --|> FB_Base : extends

    class ITF_CM_MotorDol_Hardware {
        <<interface>>
    }

    FB_CM_MotorDol_Hardware ..|> ITF_CM_MotorDol_Hardware : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GSBF_Common) | Main method of the FB |
| [p_itfFbForward](ITF_DigitalInput-%28ITF%29-GSBF_Common) | Property | ITF_DigitalInput | FB_CM_MotorDol_Hardware | Get/Set hardware interface |
| [p_itfFbReverse](ITF_DigitalInput-%28ITF%29-GSBF_Common) | Property | ITF_DigitalInput | FB_CM_MotorDol_Hardware | Get/Set hardware interface |
| [p_itfForward](ITF_DigitalOutput-%28ITF%29-GSBF_Common) | Property | ITF_DigitalOutput | FB_CM_MotorDol_Hardware | Get/Set hardware interface |
| [p_itfReverse](ITF_DigitalOutput-%28ITF%29-GSBF_Common) | Property | ITF_DigitalOutput | FB_CM_MotorDol_Hardware | Get/Set hardware interface |
| [p_itfStart](ITF_DigitalOutput-%28ITF%29-GSBF_Common) | Property | ITF_DigitalOutput | FB_CM_MotorDol_Hardware | Get/Set hardware interface |
| [p_itfThThermOk](ITF_DigitalInput-%28ITF%29-GSBF_Common) | Property | ITF_DigitalInput | FB_CM_MotorDol_Hardware | Get/Set hardware interface |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_fbThThermOk` | [FB_DigitalInput](FB_DigitalInput-%28POU%29-GSBF_Common) |  |
| `s_fbFbForward` | [FB_DigitalInput](FB_DigitalInput-%28POU%29-GSBF_Common) |  |
| `s_fbFbReverse` | [FB_DigitalInput](FB_DigitalInput-%28POU%29-GSBF_Common) |  |
| `s_fbStart` | [FB_DigitalOutput](FB_DigitalOutput-%28POU%29-GSBF_Common) |  |
| `s_fbForward` | [FB_DigitalOutput](FB_DigitalOutput-%28POU%29-GSBF_Common) |  |
| `s_fbReverse` | [FB_DigitalOutput](FB_DigitalOutput-%28POU%29-GSBF_Common) |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfFbForward` | `ITF_DigitalInput` | FB_CM_MotorDol_Hardware | Get/Set hardware interface |
| `p_itfFbReverse` | `ITF_DigitalInput` | FB_CM_MotorDol_Hardware | Get/Set hardware interface |
| `p_itfForward` | `ITF_DigitalOutput` | FB_CM_MotorDol_Hardware | Get/Set hardware interface |
| `p_itfReverse` | `ITF_DigitalOutput` | FB_CM_MotorDol_Hardware | Get/Set hardware interface |
| `p_itfStart` | `ITF_DigitalOutput` | FB_CM_MotorDol_Hardware | Get/Set hardware interface |
| `p_itfThThermOk` | `ITF_DigitalInput` | FB_CM_MotorDol_Hardware | Get/Set hardware interface |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
