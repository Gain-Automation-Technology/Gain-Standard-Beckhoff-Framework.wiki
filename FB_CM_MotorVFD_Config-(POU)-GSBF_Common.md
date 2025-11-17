
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_Config/FB_CM_MotorVFD_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_Config/FB_CM_MotorVFD_Config.TcPOU)

# FB_CM_MotorVFD_Config (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)
## Class Diagram

```mermaid
classDiagram
    class FB_CM_MotorVFD_Config {
        +m_Main() : FB_Base
        +p_bCfgEnableActSpeedFeedBack
        +p_itfActCurrent
        +p_itfActSpeed
        +p_itfAlmDriveOverload
        +p_itfAlmThermal
        +p_itfDirection
        +p_itfDriveOverload
        +p_itfReset
        +p_itfRun
        +p_itfSetSpeed
        +p_itfStart
        +p_itfThThermOk
        +p_bCfgEnableReverse : FB_CM_Motor_Base_Config
        +p_tmCfgOutputStartDelay : FB_CM_Motor_Base_Config
        +p_tmCfgReversingDelay : FB_CM_Motor_Base_Config
        +p_tmCfgStartDelay : FB_CM_Motor_Base_Config
        +p_stCfgEventEntry : FB_CM_Base_Config
        +p_sInstancePath : FB_Base
        +s_bCfgEnableActSpeedFeedBack : BOOL
        +s_itfThThermOk : ITF_DigitalInput_Config
        +s_itfDriveOverload : ITF_DigitalInput_Config
        +s_itfActSpeed : ITF_AnalogInput_Config
        +s_itfActCurrent : ITF_AnalogInput_Config
        +s_itfStart : ITF_DigitalOutput_Config
        +s_itfForward : ITF_DigitalOutput_Config
        +s_itfReverse : ITF_DigitalOutput_Config
        +s_itfReset : ITF_DigitalOutput_Config
        +s_itfSetSpeed : ITF_AnalogOutput_Config
        +s_itfSetRampUp : ITF_AnalogOutput_Config
        +s_itfSetRampDown : ITF_AnalogOutput_Config
        +s_itfAlmThermal : ITF_AlarmHandler_Config
        +s_itfAlmDriveOverload : ITF_AlarmHandler_Config
    }

    class FB_CM_Motor_Base_Config {
    }

    FB_CM_MotorVFD_Config --|> FB_CM_Motor_Base_Config : extends

    class ITF_CM_MotorVFD_Config {
        <<interface>>
    }

    FB_CM_MotorVFD_Config ..|> ITF_CM_MotorVFD_Config : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GSBF_Common) | Main method of the FB |
| p_bCfgEnableActSpeedFeedBack | Property | BOOL | FB_CM_MotorVFD_Config | Get/Set configuration |
| p_bCfgEnableReverse | Property | BOOL | [FB_CM_Motor_Base_Config](FB_CM_Motor_Base_Config-%28POU%29-GSBF_Common) | Get/Set configuration |
| [p_itfActCurrent](ITF_AnalogInput_Config-%28ITF%29-GSBF_Common) | Property | ITF_AnalogInput_Config | FB_CM_MotorVFD_Config | Get/Set configuration |
| [p_itfActSpeed](ITF_AnalogInput_Config-%28ITF%29-GSBF_Common) | Property | ITF_AnalogInput_Config | FB_CM_MotorVFD_Config | Get/Set configuration |
| [p_itfAlmDriveOverload](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | Property | ITF_AlarmHandler_Config | FB_CM_MotorVFD_Config | Get/Set configuration |
| [p_itfAlmThermal](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | Property | ITF_AlarmHandler_Config | FB_CM_MotorVFD_Config | Get/Set configuration |
| p_itfDirection | Property | itf_DigitalOutput_Config | FB_CM_MotorVFD_Config | Get/Set configuration |
| [p_itfDriveOverload](ITF_DigitalInput_Config-%28ITF%29-GSBF_Common) | Property | ITF_DigitalInput_Config | FB_CM_MotorVFD_Config | Get/Set configuration |
| [p_itfReset](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | Property | ITF_DigitalOutput_Config | FB_CM_MotorVFD_Config | Get/Set configuration |
| p_itfRun | Property | itf_DigitalOutput_Config | FB_CM_MotorVFD_Config | Get/Set configuration |
| [p_itfSetSpeed](ITF_AnalogOutput_config-%28ITF%29-GSBF_Common) | Property | ITF_AnalogOutput_config | FB_CM_MotorVFD_Config | Get/Set configuration |
| p_itfStart | Property | itf_DigitalOutput_Config | FB_CM_MotorVFD_Config | Get/Set configuration |
| p_itfThThermOk | Property | itf_DigitalInput_Config | FB_CM_MotorVFD_Config | Get/Set configuration |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |
| p_stCfgEventEntry | Property | TcEventEntry | [FB_CM_Base_Config](FB_CM_Base_Config-%28POU%29-GSBF_Common) | Optional. Event entry |
| p_tmCfgOutputStartDelay | Property | TIME | [FB_CM_Motor_Base_Config](FB_CM_Motor_Base_Config-%28POU%29-GSBF_Common) | Get/Set configuration |
| p_tmCfgReversingDelay | Property | TIME | [FB_CM_Motor_Base_Config](FB_CM_Motor_Base_Config-%28POU%29-GSBF_Common) | Get/Set configuration |
| p_tmCfgStartDelay | Property | TIME | [FB_CM_Motor_Base_Config](FB_CM_Motor_Base_Config-%28POU%29-GSBF_Common) | Get/Set configuration |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Motor_Base_Config](FB_CM_Motor_Base_Config-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_bCfgEnableActSpeedFeedBack` | `BOOL` |  |
| `s_itfThThermOk` | [ITF_DigitalInput_Config](ITF_DigitalInput_Config-%28ITF%29-GSBF_Common) |  |
| `s_itfDriveOverload` | [ITF_DigitalInput_Config](ITF_DigitalInput_Config-%28ITF%29-GSBF_Common) |  |
| `s_itfActSpeed` | [ITF_AnalogInput_Config](ITF_AnalogInput_Config-%28ITF%29-GSBF_Common) |  |
| `s_itfActCurrent` | [ITF_AnalogInput_Config](ITF_AnalogInput_Config-%28ITF%29-GSBF_Common) |  |
| `s_itfStart` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) |  |
| `s_itfForward` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) |  |
| `s_itfReverse` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) |  |
| `s_itfReset` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) |  |
| `s_itfSetSpeed` | `ITF_AnalogOutput_Config` |  |
| `s_itfSetRampUp` | `ITF_AnalogOutput_Config` |  |
| `s_itfSetRampDown` | `ITF_AnalogOutput_Config` |  |
| `s_itfAlmThermal` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) |  |
| `s_itfAlmDriveOverload` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bCfgEnableActSpeedFeedBack` | `BOOL` | FB_CM_MotorVFD_Config | Get/Set configuration |
| `p_itfActCurrent` | `ITF_AnalogInput_Config` | FB_CM_MotorVFD_Config | Get/Set configuration |
| `p_itfActSpeed` | `ITF_AnalogInput_Config` | FB_CM_MotorVFD_Config | Get/Set configuration |
| `p_itfAlmDriveOverload` | `ITF_AlarmHandler_Config` | FB_CM_MotorVFD_Config | Get/Set configuration |
| `p_itfAlmThermal` | `ITF_AlarmHandler_Config` | FB_CM_MotorVFD_Config | Get/Set configuration |
| `p_itfDirection` | `itf_DigitalOutput_Config` | FB_CM_MotorVFD_Config | Get/Set configuration |
| `p_itfDriveOverload` | `ITF_DigitalInput_Config` | FB_CM_MotorVFD_Config | Get/Set configuration |
| `p_itfReset` | `ITF_DigitalOutput_Config` | FB_CM_MotorVFD_Config | Get/Set configuration |
| `p_itfRun` | `itf_DigitalOutput_Config` | FB_CM_MotorVFD_Config | Get/Set configuration |
| `p_itfSetSpeed` | `ITF_AnalogOutput_config` | FB_CM_MotorVFD_Config | Get/Set configuration |
| `p_itfStart` | `itf_DigitalOutput_Config` | FB_CM_MotorVFD_Config | Get/Set configuration |
| `p_itfThThermOk` | `itf_DigitalInput_Config` | FB_CM_MotorVFD_Config | Get/Set configuration |
| `p_bCfgEnableReverse` | `BOOL` | FB_CM_Motor_Base_Config | Get/Set configuration |
| `p_tmCfgOutputStartDelay` | `TIME` | FB_CM_Motor_Base_Config | Get/Set configuration |
| `p_tmCfgReversingDelay` | `TIME` | FB_CM_Motor_Base_Config | Get/Set configuration |
| `p_tmCfgStartDelay` | `TIME` | FB_CM_Motor_Base_Config | Get/Set configuration |
| `p_stCfgEventEntry` | `TcEventEntry` | FB_CM_Base_Config | Optional. Event entry |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
