
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoStepper/_Alarms/FB_CM_ServoStepper_Alarms.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoStepper/_Alarms/FB_CM_ServoStepper_Alarms.TcPOU)


# FB_CM_ServoStepper_Alarms (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_CM_ServoStepper_Alarms {
        +p_itfAlmNotRef : ITF_AlarmHandler
        +p_itfAlmRefRunning : ITF_AlarmHandler
        +p_itfAlmRefToLong : ITF_AlarmHandler
        +p_itfAlmServoDrive : ITF_AlarmHandler
        +p_itfAlmNotReady : ITF_AlarmHandler [FB_CM_Servo_Base_Alarms]
        +p_itfAlmAxis : ITF_AlarmHandler [FB_CM_Encoder_Base_Alarms]
        +p_itfAlmServoCommand : ITF_AlarmHandler [FB_CM_Encoder_Base_Alarms]
        +p_itfAlmWriteEncoderOffset : ITF_AlarmHandler [FB_CM_Encoder_Base_Alarms]
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main() [FB_Base]
    }

    class FB_CM_Servo_Base_Alarms {
    }

    FB_CM_ServoStepper_Alarms --|> FB_CM_Servo_Base_Alarms : extends

    class ITF_CM_ServoStepper_Alarms {
        <<interface>>
    }

    FB_CM_ServoStepper_Alarms ..|> ITF_CM_ServoStepper_Alarms : implements
```










## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfAlmNotRef` | `ITF_AlarmHandler` |  | Get/Set alarm interface |
| `p_itfAlmRefRunning` | `ITF_AlarmHandler` |  | Get/Set alarm interface |
| `p_itfAlmRefToLong` | `ITF_AlarmHandler` |  | Get/Set alarm interface |
| `p_itfAlmServoDrive` | `ITF_AlarmHandler` |  | Get/Set alarm interface |
| `p_itfAlmNotReady` | `ITF_AlarmHandler` | FB_CM_Servo_Base_Alarms | Get/Set alarm interface |
| `p_itfAlmAxis` | `ITF_AlarmHandler` | FB_CM_Encoder_Base_Alarms | Get/Set alarm interface |
| `p_itfAlmServoCommand` | `ITF_AlarmHandler` | FB_CM_Encoder_Base_Alarms | Get/Set alarm interface |
| `p_itfAlmWriteEncoderOffset` | `ITF_AlarmHandler` | FB_CM_Encoder_Base_Alarms | Get/Set alarm interface |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods
<details>
<summary><strong>m_Main <em>(inherited from <a href="GSBF_Common/POUs/5_Auxiliary/Base/FB_Base">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
