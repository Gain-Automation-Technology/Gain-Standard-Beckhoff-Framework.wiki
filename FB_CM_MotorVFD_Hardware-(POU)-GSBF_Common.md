
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_Hardware/FB_CM_MotorVFD_Hardware.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_Hardware/FB_CM_MotorVFD_Hardware.TcPOU)

# FB_CM_MotorVFD_Hardware (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)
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
        +s_fbThThermOk : FB_DigitalInput
        +s_fbDriveOverload : FB_DigitalInput
        +s_fbReady : FB_DigitalInput
        +s_fbActSpeed : FB_AnalogInput
        +s_fbActCurrent : FB_AnalogInput
        +s_fbReset : FB_DigitalOutput
        +s_fbRun : FB_DigitalOutput
        +s_fbDirection : FB_DigitalOutput
        +s_fbSetSpeed : FB_AnalogOutput
    }

    class FB_Base {
    }

    FB_CM_MotorVFD_Hardware --|> FB_Base : extends

    class ITF_CM_MotorVFD_Hardware {
        <<interface>>
    }

    FB_CM_MotorVFD_Hardware ..|> ITF_CM_MotorVFD_Hardware : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GSBF_Common) | Main method of the FB |
| [p_itfActCurrent](ITF_AnalogInput-%28ITF%29-GSBF_Common) | Property | ITF_AnalogInput | FB_CM_MotorVFD_Hardware |  |
| [p_itfActSpeed](ITF_AnalogInput-%28ITF%29-GSBF_Common) | Property | ITF_AnalogInput | FB_CM_MotorVFD_Hardware |  |
| [p_itfDirection](ITF_DigitalOutput-%28ITF%29-GSBF_Common) | Property | ITF_DigitalOutput | FB_CM_MotorVFD_Hardware | Get/Set hardware interface |
| [p_itfDriveOverload](ITF_DigitalInput-%28ITF%29-GSBF_Common) | Property | ITF_DigitalInput | FB_CM_MotorVFD_Hardware |  |
| [p_itfReady](ITF_DigitalInput-%28ITF%29-GSBF_Common) | Property | ITF_DigitalInput | FB_CM_MotorVFD_Hardware |  |
| [p_itfReset](ITF_DigitalOutput-%28ITF%29-GSBF_Common) | Property | ITF_DigitalOutput | FB_CM_MotorVFD_Hardware |  |
| [p_itfRun](ITF_DigitalOutput-%28ITF%29-GSBF_Common) | Property | ITF_DigitalOutput | FB_CM_MotorVFD_Hardware | Get/Set hardware interface |
| [p_itfSetSpeed](ITF_AnalogOutput-%28ITF%29-GSBF_Common) | Property | ITF_AnalogOutput | FB_CM_MotorVFD_Hardware |  |
| [p_itfThThermOk](ITF_DigitalInput-%28ITF%29-GSBF_Common) | Property | ITF_DigitalInput | FB_CM_MotorVFD_Hardware | Get/Set hardware interface |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_fbThThermOk` | [FB_DigitalInput](FB_DigitalInput-%28POU%29-GSBF_Common) |  |
| `s_fbDriveOverload` | [FB_DigitalInput](FB_DigitalInput-%28POU%29-GSBF_Common) |  |
| `s_fbReady` | [FB_DigitalInput](FB_DigitalInput-%28POU%29-GSBF_Common) |  |
| `s_fbActSpeed` | [FB_AnalogInput](FB_AnalogInput-%28POU%29-GSBF_Common) |  |
| `s_fbActCurrent` | [FB_AnalogInput](FB_AnalogInput-%28POU%29-GSBF_Common) |  |
| `s_fbReset` | [FB_DigitalOutput](FB_DigitalOutput-%28POU%29-GSBF_Common) |  |
| `s_fbRun` | [FB_DigitalOutput](FB_DigitalOutput-%28POU%29-GSBF_Common) |  |
| `s_fbDirection` | [FB_DigitalOutput](FB_DigitalOutput-%28POU%29-GSBF_Common) |  |
| `s_fbSetSpeed` | [FB_AnalogOutput](FB_AnalogOutput-%28POU%29-GSBF_Common) |  |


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
