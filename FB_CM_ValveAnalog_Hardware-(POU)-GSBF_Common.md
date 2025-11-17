
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Hardware/FB_CM_ValveAnalog_Hardware.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Hardware/FB_CM_ValveAnalog_Hardware.TcPOU)

# FB_CM_ValveAnalog_Hardware (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)
## Class Diagram

```mermaid
classDiagram
    class FB_CM_ValveAnalog_Hardware {
        +m_Main() : FB_Base
        +p_itfActPosition
        +p_itfReqPosition
        +p_sInstancePath : FB_Base
        +s_aoReqPosition : FB_AnalogOutput
        +s_aiActPosition : FB_AnalogInput
    }

    class FB_Base {
    }

    FB_CM_ValveAnalog_Hardware --|> FB_Base : extends

    class ITF_CM_ValveAnalog_Hardware {
        <<interface>>
    }

    FB_CM_ValveAnalog_Hardware ..|> ITF_CM_ValveAnalog_Hardware : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GSBF_Common) | Main method of the FB |
| [p_itfActPosition](ITF_AnalogInput-%28ITF%29-GSBF_Common) | Property | ITF_AnalogInput | FB_CM_ValveAnalog_Hardware | Get/Set hardware interface |
| [p_itfReqPosition](ITF_AnalogOutput-%28ITF%29-GSBF_Common) | Property | ITF_AnalogOutput | FB_CM_ValveAnalog_Hardware | Get/Set hardware interface |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_aoReqPosition` | [FB_AnalogOutput](FB_AnalogOutput-%28POU%29-GSBF_Common) |  |
| `s_aiActPosition` | [FB_AnalogInput](FB_AnalogInput-%28POU%29-GSBF_Common) |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfActPosition` | `ITF_AnalogInput` | FB_CM_ValveAnalog_Hardware | Get/Set hardware interface |
| `p_itfReqPosition` | `ITF_AnalogOutput` | FB_CM_ValveAnalog_Hardware | Get/Set hardware interface |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
