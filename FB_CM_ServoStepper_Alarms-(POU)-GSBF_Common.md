
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoStepper/_Alarms/FB_CM_ServoStepper_Alarms.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoStepper/_Alarms/FB_CM_ServoStepper_Alarms.TcPOU)

# FB_CM_ServoStepper_Alarms (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)
## Class Diagram

```mermaid
classDiagram
    class FB_CM_ServoStepper_Alarms {
        +m_Main() : FB_Base
        +p_itfAlmNotRef
        +p_itfAlmRefRunning
        +p_itfAlmRefToLong
        +p_itfAlmServoDrive
        +p_itfAlmNotReady : FB_CM_Servo_Base_Alarms
        +p_itfAlmAxis : FB_CM_Encoder_Base_Alarms
        +p_itfAlmServoCommand : FB_CM_Encoder_Base_Alarms
        +p_itfAlmWriteEncoderOffset : FB_CM_Encoder_Base_Alarms
        +p_sInstancePath : FB_Base
        +s_fbAlmServoDrive : FB_AlarmHandler
        +s_fbAlmRefToLong : FB_AlarmHandler
        +s_fbAlmRefRunning : FB_AlarmHandler
        +s_fbAlmNotRef : FB_AlarmHandler
    }

    class FB_CM_Servo_Base_Alarms {
    }

    FB_CM_ServoStepper_Alarms --|> FB_CM_Servo_Base_Alarms : extends

    class ITF_CM_ServoStepper_Alarms {
        <<interface>>
    }

    FB_CM_ServoStepper_Alarms ..|> ITF_CM_ServoStepper_Alarms : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GSBF_Common) | Main method of the FB |
| [p_itfAlmAxis](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Property | ITF_AlarmHandler | [FB_CM_Encoder_Base_Alarms](FB_CM_Encoder_Base_Alarms-%28POU%29-GSBF_Common) | Get/Set alarm interface |
| [p_itfAlmNotReady](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Property | ITF_AlarmHandler | [FB_CM_Servo_Base_Alarms](FB_CM_Servo_Base_Alarms-%28POU%29-GSBF_Common) | Get/Set alarm interface |
| [p_itfAlmNotRef](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Property | ITF_AlarmHandler | FB_CM_ServoStepper_Alarms | Get/Set alarm interface |
| [p_itfAlmRefRunning](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Property | ITF_AlarmHandler | FB_CM_ServoStepper_Alarms | Get/Set alarm interface |
| [p_itfAlmRefToLong](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Property | ITF_AlarmHandler | FB_CM_ServoStepper_Alarms | Get/Set alarm interface |
| [p_itfAlmServoCommand](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Property | ITF_AlarmHandler | [FB_CM_Encoder_Base_Alarms](FB_CM_Encoder_Base_Alarms-%28POU%29-GSBF_Common) | Get/Set alarm interface |
| [p_itfAlmServoDrive](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Property | ITF_AlarmHandler | FB_CM_ServoStepper_Alarms | Get/Set alarm interface |
| [p_itfAlmWriteEncoderOffset](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Property | ITF_AlarmHandler | [FB_CM_Encoder_Base_Alarms](FB_CM_Encoder_Base_Alarms-%28POU%29-GSBF_Common) | Get/Set alarm interface |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Servo_Base_Alarms](FB_CM_Servo_Base_Alarms-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_fbAlmServoDrive` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) | Error message from servo drive. Errorcode in s_stHmi. nErrorCode |
| `s_fbAlmRefToLong` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) | The traveling distance is too long at a reference run |
| `s_fbAlmRefRunning` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) | Reference run is active |
| `s_fbAlmNotRef` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) | The drive must be referenced |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfAlmNotRef` | `ITF_AlarmHandler` | FB_CM_ServoStepper_Alarms | Get/Set alarm interface |
| `p_itfAlmRefRunning` | `ITF_AlarmHandler` | FB_CM_ServoStepper_Alarms | Get/Set alarm interface |
| `p_itfAlmRefToLong` | `ITF_AlarmHandler` | FB_CM_ServoStepper_Alarms | Get/Set alarm interface |
| `p_itfAlmServoDrive` | `ITF_AlarmHandler` | FB_CM_ServoStepper_Alarms | Get/Set alarm interface |
| `p_itfAlmNotReady` | `ITF_AlarmHandler` | FB_CM_Servo_Base_Alarms | Get/Set alarm interface |
| `p_itfAlmAxis` | `ITF_AlarmHandler` | FB_CM_Encoder_Base_Alarms | Get/Set alarm interface |
| `p_itfAlmServoCommand` | `ITF_AlarmHandler` | FB_CM_Encoder_Base_Alarms | Get/Set alarm interface |
| `p_itfAlmWriteEncoderOffset` | `ITF_AlarmHandler` | FB_CM_Encoder_Base_Alarms | Get/Set alarm interface |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
