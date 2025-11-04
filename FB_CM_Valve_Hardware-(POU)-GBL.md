
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Hardware/FB_CM_Valve_Hardware.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Hardware/FB_CM_Valve_Hardware.TcPOU)

# FB_CM_Valve_Hardware (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_Valve_Hardware {
        +m_Main() : FB_Base
        +p_ItfFbOff
        +p_ItfFbOn
        +p_itfVvOff
        +p_itfVvOn
        +p_sInstancePath : FB_Base
        +s_fbFbOn : FB_DigitalInput
        +s_fbFbOff : FB_DigitalInput
        +s_fbVvOn : FB_DigitalOutput
        +s_fbVvOff : FB_DigitalOutput
    }

    class FB_Base {
    }

    FB_CM_Valve_Hardware --|> FB_Base : extends

    class ITF_CM_Valve_Hardware {
        <<interface>>
    }

    FB_CM_Valve_Hardware ..|> ITF_CM_Valve_Hardware : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GBL) | Main method of the FB |
| [p_ItfFbOff](ITF_DigitalInput-%28ITF%29-GBL) | Property | ITF_DigitalInput | FB_CM_Valve_Hardware | Get/Set hardware interface |
| [p_ItfFbOn](ITF_DigitalInput-%28ITF%29-GBL) | Property | ITF_DigitalInput | FB_CM_Valve_Hardware | Get/Set hardware interface |
| [p_itfVvOff](ITF_DigitalOutput-%28ITF%29-GBL) | Property | ITF_DigitalOutput | FB_CM_Valve_Hardware | Get/Set hardware interface |
| [p_itfVvOn](ITF_DigitalOutput-%28ITF%29-GBL) | Property | ITF_DigitalOutput | FB_CM_Valve_Hardware | Get/Set hardware interface |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GBL">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
