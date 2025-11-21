[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_CM_ServoVirtual_Alarms (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoVirtual/_Alarms/FB_CM_ServoVirtual_Alarms.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoVirtual/_Alarms/FB_CM_ServoVirtual_Alarms.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_itfAlmNotReady` | Property | `ITF_AlarmHandler` | FB_CM_Servo_Base_Alarms | Get/Set alarm interface |
| `p_itfAlmAxis` | Property | `ITF_AlarmHandler` | FB_CM_Encoder_Base_Alarms | Get/Set alarm interface |
| `p_itfAlmServoCommand` | Property | `ITF_AlarmHandler` | FB_CM_Encoder_Base_Alarms | Get/Set alarm interface |
| `p_itfAlmWriteEncoderOffset` | Property | `ITF_AlarmHandler` | FB_CM_Encoder_Base_Alarms | Get/Set alarm interface |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_CM_ServoVirtual_Alarms EXTENDS FB_CM_Servo_Base_Alarms IMPLEMENTS ITF_CM_ServoVirtual_Alarms
VAR
END_VAR
```
