
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Config/FB_CM_ValveAnalog_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Config/FB_CM_ValveAnalog_Config.TcPOU)

# FB_CM_ValveAnalog_Config (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)
## Class Diagram

```mermaid
classDiagram
    class FB_CM_ValveAnalog_Config {
        +m_Main() : FB_Base
        +p_fInPosMargin
        +p_fMaxPosition
        +p_fMinPosition
        +p_itfCfgAiActPosition
        +p_itfCfgAlmFeedbackPosition
        +p_itfCfgAlmNotMoving
        +p_itfCfgAoReqPosition
        +p_tmTotalMovingTime
        +p_bCfgBiStable : FB_CM_Valve_Base_Config
        +p_bCfgStateOnError : FB_CM_Valve_Base_Config
        +p_tmCfgBiStableDelay : FB_CM_Valve_Base_Config
        +p_stCfgEventEntry : FB_CM_Base_Config
        +p_sInstancePath : FB_Base
        +s_itfCfgAlmFeedbackPosition : ITF_AlarmHandler_Config
        +s_itfCfgAlmNotMoving : ITF_AlarmHandler_Config
        +s_itfCfgaoReqPosition : ITF_AnalogOutput_config
        +s_itfCfgaiActPosition : ITF_AnalogInput_Config
        +s_fMaxPosition : LREAL
        +s_fMinPosition : LREAL
        +s_fInPosMargin : LREAL
        +s_tmTotalMovingTime : TIME
    }

    class FB_CM_Valve_Base_Config {
    }

    FB_CM_ValveAnalog_Config --|> FB_CM_Valve_Base_Config : extends

    class ITF_CM_ValveAnalog_Config {
        <<interface>>
    }

    FB_CM_ValveAnalog_Config ..|> ITF_CM_ValveAnalog_Config : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GSBF_Common) | Main method of the FB |
| p_bCfgBiStable | Property | BOOL | [FB_CM_Valve_Base_Config](FB_CM_Valve_Base_Config-%28POU%29-GSBF_Common) | Get/Set configuration |
| [p_bCfgStateOnError](E_CM_Valve_Base_StateOnError_Type-%28DUT%29-GSBF_Common) | Property | E_CM_Valve_Base_StateOnError_Type | [FB_CM_Valve_Base_Config](FB_CM_Valve_Base_Config-%28POU%29-GSBF_Common) | Get/Set configuration |
| p_fInPosMargin | Property | LREAL | FB_CM_ValveAnalog_Config | Get/Set configuration |
| p_fMaxPosition | Property | LREAL | FB_CM_ValveAnalog_Config | Get/Set configuration |
| p_fMinPosition | Property | LREAL | FB_CM_ValveAnalog_Config | Get/Set configuration |
| [p_itfCfgAiActPosition](ITF_AnalogInput_Config-%28ITF%29-GSBF_Common) | Property | ITF_AnalogInput_Config | FB_CM_ValveAnalog_Config | Get/Set configuration |
| [p_itfCfgAlmFeedbackPosition](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | Property | ITF_AlarmHandler_Config | FB_CM_ValveAnalog_Config | Get/Set configuration |
| [p_itfCfgAlmNotMoving](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | Property | ITF_AlarmHandler_Config | FB_CM_ValveAnalog_Config | Get/Set configuration |
| [p_itfCfgAoReqPosition](ITF_AnalogOutput_config-%28ITF%29-GSBF_Common) | Property | ITF_AnalogOutput_config | FB_CM_ValveAnalog_Config | Get/Set configuration |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |
| p_stCfgEventEntry | Property | TcEventEntry | [FB_CM_Base_Config](FB_CM_Base_Config-%28POU%29-GSBF_Common) | Optional. Event entry |
| p_tmCfgBiStableDelay | Property | TIME | [FB_CM_Valve_Base_Config](FB_CM_Valve_Base_Config-%28POU%29-GSBF_Common) | Get/Set configuration |
| p_tmTotalMovingTime | Property | TIME | FB_CM_ValveAnalog_Config | Get/Set configuration |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Valve_Base_Config](FB_CM_Valve_Base_Config-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_itfCfgAlmFeedbackPosition` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) |  |
| `s_itfCfgAlmNotMoving` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) |  |
| `s_itfCfgaoReqPosition` | [ITF_AnalogOutput_config](ITF_AnalogOutput_config-%28ITF%29-GSBF_Common) |  |
| `s_itfCfgaiActPosition` | [ITF_AnalogInput_Config](ITF_AnalogInput_Config-%28ITF%29-GSBF_Common) |  |
| `s_fMaxPosition` | `LREAL` |  |
| `s_fMinPosition` | `LREAL` |  |
| `s_fInPosMargin` | `LREAL` |  |
| `s_tmTotalMovingTime` | `TIME` |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_fInPosMargin` | `LREAL` | FB_CM_ValveAnalog_Config | Get/Set configuration |
| `p_fMaxPosition` | `LREAL` | FB_CM_ValveAnalog_Config | Get/Set configuration |
| `p_fMinPosition` | `LREAL` | FB_CM_ValveAnalog_Config | Get/Set configuration |
| `p_itfCfgAiActPosition` | `ITF_AnalogInput_Config` | FB_CM_ValveAnalog_Config | Get/Set configuration |
| `p_itfCfgAlmFeedbackPosition` | `ITF_AlarmHandler_Config` | FB_CM_ValveAnalog_Config | Get/Set configuration |
| `p_itfCfgAlmNotMoving` | `ITF_AlarmHandler_Config` | FB_CM_ValveAnalog_Config | Get/Set configuration |
| `p_itfCfgAoReqPosition` | `ITF_AnalogOutput_config` | FB_CM_ValveAnalog_Config | Get/Set configuration |
| `p_tmTotalMovingTime` | `TIME` | FB_CM_ValveAnalog_Config | Get/Set configuration |
| `p_bCfgBiStable` | `BOOL` | FB_CM_Valve_Base_Config | Get/Set configuration |
| `p_bCfgStateOnError` | `E_CM_Valve_Base_StateOnError_Type` | FB_CM_Valve_Base_Config | Get/Set configuration |
| `p_tmCfgBiStableDelay` | `TIME` | FB_CM_Valve_Base_Config | Get/Set configuration |
| `p_stCfgEventEntry` | `TcEventEntry` | FB_CM_Base_Config | Optional. Event entry |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
