
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_Alarms/FB_CM_Encoder_Base_Alarms.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_Alarms/FB_CM_Encoder_Base_Alarms.TcPOU)

# FB_CM_Encoder_Base_Alarms (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)
## Class Diagram

```mermaid
classDiagram
    class FB_CM_Encoder_Base_Alarms {
        +m_Main() : FB_Base
        +p_itfAlmAxis
        +p_itfAlmServoCommand
        +p_itfAlmWriteEncoderOffset
        +p_sInstancePath : FB_Base
        +s_fbAlmAxis : FB_AlarmHandler
        +s_fbAlmServoCommand : FB_AlarmHandler
        +s_fbAlmWriteEncoderOffset : FB_AlarmHandler
    }

    class FB_Base {
    }

    FB_CM_Encoder_Base_Alarms --|> FB_Base : extends

    class ITF_CM_Encoder_Base_Alarms {
        <<interface>>
    }

    FB_CM_Encoder_Base_Alarms ..|> ITF_CM_Encoder_Base_Alarms : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GSBF_Common) | Main method of the FB |
| [p_itfAlmAxis](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Property | ITF_AlarmHandler | FB_CM_Encoder_Base_Alarms | Get/Set alarm interface |
| [p_itfAlmServoCommand](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Property | ITF_AlarmHandler | FB_CM_Encoder_Base_Alarms | Get/Set alarm interface |
| [p_itfAlmWriteEncoderOffset](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Property | ITF_AlarmHandler | FB_CM_Encoder_Base_Alarms | Get/Set alarm interface |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_fbAlmAxis` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) | Error message from nc axis. Errorcode in s_stHmi. nErrorCode |
| `s_fbAlmServoCommand` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) | Error function commands |
| `s_fbAlmWriteEncoderOffset` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) | Timeout uploading encoder offset |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfAlmAxis` | `ITF_AlarmHandler` | FB_CM_Encoder_Base_Alarms | Get/Set alarm interface |
| `p_itfAlmServoCommand` | `ITF_AlarmHandler` | FB_CM_Encoder_Base_Alarms | Get/Set alarm interface |
| `p_itfAlmWriteEncoderOffset` | `ITF_AlarmHandler` | FB_CM_Encoder_Base_Alarms | Get/Set alarm interface |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
