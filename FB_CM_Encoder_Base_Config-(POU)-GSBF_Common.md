
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_Config/FB_CM_Encoder_Base_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_Config/FB_CM_Encoder_Base_Config.TcPOU)

# FB_CM_Encoder_Base_Config (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)
## Class Diagram

```mermaid
classDiagram
    class FB_CM_Encoder_Base_Config {
        +m_Main() : FB_Base
        +p_bEnableCalibration
        +p_eAxisType
        +p_fSetReferencePos
        +p_itfAlmAxis
        +p_itfAlmServoCommand
        +p_itfAlmWriteEncoderOffset
        +p_stCfgEventEntry : FB_CM_Base_Config
        +p_sInstancePath : FB_Base
        +s_itfAlmServoCommand : ITF_AlarmHandler_Config
        +s_itfAlmWriteEncoderOffset : ITF_AlarmHandler_Config
        +s_itfAlmAxis : ITF_AlarmHandler_Config
        +s_eAxisType : E_CM_Encoder_AxisType
        +s_bEnableCalibration : BOOL
        +s_fSetReferencePos : LREAL
    }

    class FB_CM_Base_Config {
    }

    FB_CM_Encoder_Base_Config --|> FB_CM_Base_Config : extends

    class ITF_CM_Encoder_Base_Config {
        <<interface>>
    }

    FB_CM_Encoder_Base_Config ..|> ITF_CM_Encoder_Base_Config : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GSBF_Common) | Main method of the FB |
| p_bEnableCalibration | Property | BOOL | FB_CM_Encoder_Base_Config | Get/Set configuration |
| [p_eAxisType](E_CM_Encoder_AxisType-%28DUT%29-GSBF_Common) | Property | E_CM_Encoder_AxisType | FB_CM_Encoder_Base_Config | Get/Set configuration |
| p_fSetReferencePos | Property | LREAL | FB_CM_Encoder_Base_Config | Get/Set configuration |
| [p_itfAlmAxis](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | Property | ITF_AlarmHandler_Config | FB_CM_Encoder_Base_Config | Get/Set configuration |
| [p_itfAlmServoCommand](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | Property | ITF_AlarmHandler_Config | FB_CM_Encoder_Base_Config | Get/Set configuration |
| [p_itfAlmWriteEncoderOffset](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | Property | ITF_AlarmHandler_Config | FB_CM_Encoder_Base_Config | Get/Set configuration |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |
| p_stCfgEventEntry | Property | TcEventEntry | [FB_CM_Base_Config](FB_CM_Base_Config-%28POU%29-GSBF_Common) | Optional. Event entry |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Base_Config](FB_CM_Base_Config-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_itfAlmServoCommand` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | Error function commands |
| `s_itfAlmWriteEncoderOffset` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | Timeout uploading encoder offset |
| `s_itfAlmAxis` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | NC axis has an alarm |
| `s_eAxisType` | [E_CM_Encoder_AxisType](E_CM_Encoder_AxisType-%28DUT%29-GSBF_Common) | Axis type - used for sending the act pos to hmi |
| `s_bEnableCalibration` | `BOOL` | Enable Calibration button only available with an absolute encoder |
| `s_fSetReferencePos` | `LREAL` | Reference position |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bEnableCalibration` | `BOOL` | FB_CM_Encoder_Base_Config | Get/Set configuration |
| `p_eAxisType` | `E_CM_Encoder_AxisType` | FB_CM_Encoder_Base_Config | Get/Set configuration |
| `p_fSetReferencePos` | `LREAL` | FB_CM_Encoder_Base_Config | Get/Set configuration |
| `p_itfAlmAxis` | `ITF_AlarmHandler_Config` | FB_CM_Encoder_Base_Config | Get/Set configuration |
| `p_itfAlmServoCommand` | `ITF_AlarmHandler_Config` | FB_CM_Encoder_Base_Config | Get/Set configuration |
| `p_itfAlmWriteEncoderOffset` | `ITF_AlarmHandler_Config` | FB_CM_Encoder_Base_Config | Get/Set configuration |
| `p_stCfgEventEntry` | `TcEventEntry` | FB_CM_Base_Config | Optional. Event entry |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
