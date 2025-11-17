
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Config/FB_CM_Valve_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Config/FB_CM_Valve_Config.TcPOU)

# FB_CM_Valve_Config (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)
## Class Diagram

```mermaid
classDiagram
    class FB_CM_Valve_Config {
        +m_Main() : FB_Base
        +p_itfCfgAlmFeedbackBothOn
        +p_itfCfgAlmFeedbackOff
        +p_itfCfgAlmFeedbackOn
        +p_ItfFeedbackOff
        +p_ItfFeedbackOn
        +p_itfVvOff
        +p_itfVvOn
        +p_bCfgBiStable : FB_CM_Valve_Base_Config
        +p_bCfgStateOnError : FB_CM_Valve_Base_Config
        +p_tmCfgBiStableDelay : FB_CM_Valve_Base_Config
        +p_stCfgEventEntry : FB_CM_Base_Config
        +p_sInstancePath : FB_Base
        +s_itfCfgAlmFeedbackOn : ITF_AlarmHandler_Config
        +s_itfCfgAlmFeedbackOff : ITF_AlarmHandler_Config
        +s_itfCfgAlmFeedbackBothOn : ITF_AlarmHandler_Config
        +s_itfFeedbackOn : ITF_DigitalInput_Config
        +s_itfFeedbackOff : ITF_DigitalInput_Config
        +s_itfVvOn : ITF_DigitalOutput_Config
        +s_itfVvOff : ITF_DigitalOutput_Config
    }

    class FB_CM_Valve_Base_Config {
    }

    FB_CM_Valve_Config --|> FB_CM_Valve_Base_Config : extends

    class ITF_CM_Valve_Config {
        <<interface>>
    }

    FB_CM_Valve_Config ..|> ITF_CM_Valve_Config : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GSBF_Common) | Main method of the FB |
| [p_ItfFeedbackOff](ITF_DigitalInput_Config-%28ITF%29-GSBF_Common) | Property | ITF_DigitalInput_Config | FB_CM_Valve_Config | Get/Set configuration |
| [p_ItfFeedbackOn](ITF_DigitalInput_Config-%28ITF%29-GSBF_Common) | Property | ITF_DigitalInput_Config | FB_CM_Valve_Config | Get/Set configuration |
| p_bCfgBiStable | Property | BOOL | [FB_CM_Valve_Base_Config](FB_CM_Valve_Base_Config-%28POU%29-GSBF_Common) | Get/Set configuration |
| [p_bCfgStateOnError](E_CM_Valve_Base_StateOnError_Type-%28DUT%29-GSBF_Common) | Property | E_CM_Valve_Base_StateOnError_Type | [FB_CM_Valve_Base_Config](FB_CM_Valve_Base_Config-%28POU%29-GSBF_Common) | Get/Set configuration |
| [p_itfCfgAlmFeedbackBothOn](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | Property | ITF_AlarmHandler_Config | FB_CM_Valve_Config | Get/Set configuration |
| [p_itfCfgAlmFeedbackOff](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | Property | ITF_AlarmHandler_Config | FB_CM_Valve_Config | Get/Set configuration |
| [p_itfCfgAlmFeedbackOn](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | Property | ITF_AlarmHandler_Config | FB_CM_Valve_Config | Get/Set configuration |
| [p_itfVvOff](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | Property | ITF_DigitalOutput_Config | FB_CM_Valve_Config | Get/Set configuration |
| [p_itfVvOn](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | Property | ITF_DigitalOutput_Config | FB_CM_Valve_Config | Get/Set configuration |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |
| p_stCfgEventEntry | Property | TcEventEntry | [FB_CM_Base_Config](FB_CM_Base_Config-%28POU%29-GSBF_Common) | Optional. Event entry |
| p_tmCfgBiStableDelay | Property | TIME | [FB_CM_Valve_Base_Config](FB_CM_Valve_Base_Config-%28POU%29-GSBF_Common) | Get/Set configuration |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Valve_Base_Config](FB_CM_Valve_Base_Config-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_itfCfgAlmFeedbackOn` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) |  |
| `s_itfCfgAlmFeedbackOff` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) |  |
| `s_itfCfgAlmFeedbackBothOn` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) |  |
| `s_itfFeedbackOn` | [ITF_DigitalInput_Config](ITF_DigitalInput_Config-%28ITF%29-GSBF_Common) | Number of digital inputs configs for the feedback of the valve when ON |
| `s_itfFeedbackOff` | [ITF_DigitalInput_Config](ITF_DigitalInput_Config-%28ITF%29-GSBF_Common) | Number of digital inputs configs for the feedback of the valve when OFF |
| `s_itfVvOn` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | output control direction ON |
| `s_itfVvOff` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | output control direction OFF |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfCfgAlmFeedbackBothOn` | `ITF_AlarmHandler_Config` | FB_CM_Valve_Config | Get/Set configuration |
| `p_itfCfgAlmFeedbackOff` | `ITF_AlarmHandler_Config` | FB_CM_Valve_Config | Get/Set configuration |
| `p_itfCfgAlmFeedbackOn` | `ITF_AlarmHandler_Config` | FB_CM_Valve_Config | Get/Set configuration |
| `p_ItfFeedbackOff` | `ITF_DigitalInput_Config` | FB_CM_Valve_Config | Get/Set configuration |
| `p_ItfFeedbackOn` | `ITF_DigitalInput_Config` | FB_CM_Valve_Config | Get/Set configuration |
| `p_itfVvOff` | `ITF_DigitalOutput_Config` | FB_CM_Valve_Config | Get/Set configuration |
| `p_itfVvOn` | `ITF_DigitalOutput_Config` | FB_CM_Valve_Config | Get/Set configuration |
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
