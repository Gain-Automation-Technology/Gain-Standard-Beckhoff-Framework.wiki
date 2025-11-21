[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_CM_Servo_Base_Alarms (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/_Alarms/FB_CM_Servo_Base_Alarms.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/_Alarms/FB_CM_Servo_Base_Alarms.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_itfAlmNotReady` | Property | `ITF_AlarmHandler` | | Get/Set alarm interface |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_itfAlmAxis` | Property | `ITF_AlarmHandler` | FB_CM_Encoder_Base_Alarms | Get/Set alarm interface |
| `p_itfAlmServoCommand` | Property | `ITF_AlarmHandler` | FB_CM_Encoder_Base_Alarms | Get/Set alarm interface |
| `p_itfAlmWriteEncoderOffset` | Property | `ITF_AlarmHandler` | FB_CM_Encoder_Base_Alarms | Get/Set alarm interface |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_CM_Servo_Base_Alarms EXTENDS FB_CM_Encoder_Base_Alarms IMPLEMENTS ITF_CM_Servo_Base_Alarms
VAR
	s_fbAlmNotReady						: FB_AlarmHandler;									// The servo axis is not ready
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbAlmNotReady` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) | `` | The servo axis is not ready |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfAlmNotReady` | `ITF_AlarmHandler` |
