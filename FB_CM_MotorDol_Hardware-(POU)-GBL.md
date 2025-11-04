
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Hardware/FB_CM_MotorDol_Hardware.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Hardware/FB_CM_MotorDol_Hardware.TcPOU)

# FB_CM_MotorDol_Hardware (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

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
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GBL) | Main method of the FB |
| [p_itfFbForward](ITF_DigitalInput-%28ITF%29-GBL) | Property | ITF_DigitalInput | FB_CM_MotorDol_Hardware | Get/Set hardware interface |
| [p_itfFbReverse](ITF_DigitalInput-%28ITF%29-GBL) | Property | ITF_DigitalInput | FB_CM_MotorDol_Hardware | Get/Set hardware interface |
| [p_itfForward](ITF_DigitalOutput-%28ITF%29-GBL) | Property | ITF_DigitalOutput | FB_CM_MotorDol_Hardware | Get/Set hardware interface |
| [p_itfReverse](ITF_DigitalOutput-%28ITF%29-GBL) | Property | ITF_DigitalOutput | FB_CM_MotorDol_Hardware | Get/Set hardware interface |
| [p_itfStart](ITF_DigitalOutput-%28ITF%29-GBL) | Property | ITF_DigitalOutput | FB_CM_MotorDol_Hardware | Get/Set hardware interface |
| [p_itfThThermOk](ITF_DigitalInput-%28ITF%29-GBL) | Property | ITF_DigitalInput | FB_CM_MotorDol_Hardware | Get/Set hardware interface |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GBL">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
