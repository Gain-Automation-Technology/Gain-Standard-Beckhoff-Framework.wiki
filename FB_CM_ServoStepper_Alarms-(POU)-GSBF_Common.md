[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_CM_ServoStepper_Alarms (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoStepper/_Alarms/FB_CM_ServoStepper_Alarms.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoStepper/_Alarms/FB_CM_ServoStepper_Alarms.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_itfAlmNotRef` | Property | `ITF_AlarmHandler` | | Get/Set alarm interface |
| `p_itfAlmRefRunning` | Property | `ITF_AlarmHandler` | | Get/Set alarm interface |
| `p_itfAlmRefToLong` | Property | `ITF_AlarmHandler` | | Get/Set alarm interface |
| `p_itfAlmServoDrive` | Property | `ITF_AlarmHandler` | | Get/Set alarm interface |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_itfAlmNotReady` | Property | `ITF_AlarmHandler` | FB_CM_Servo_Base_Alarms | Get/Set alarm interface |
| `p_itfAlmAxis` | Property | `ITF_AlarmHandler` | FB_CM_Encoder_Base_Alarms | Get/Set alarm interface |
| `p_itfAlmServoCommand` | Property | `ITF_AlarmHandler` | FB_CM_Encoder_Base_Alarms | Get/Set alarm interface |
| `p_itfAlmWriteEncoderOffset` | Property | `ITF_AlarmHandler` | FB_CM_Encoder_Base_Alarms | Get/Set alarm interface |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_CM_ServoStepper_Alarms EXTENDS FB_CM_Servo_Base_Alarms IMPLEMENTS ITF_CM_ServoStepper_Alarms
VAR
	s_fbAlmServoDrive					: FB_AlarmHandler;									// Error message from servo drive. Errorcode in s_stHmi. nErrorCode 
	s_fbAlmRefToLong					: FB_AlarmHandler;									// The traveling distance is too long at a reference run 
	s_fbAlmRefRunning					: FB_AlarmHandler;									// Reference run is active 
	s_fbAlmNotRef						: FB_AlarmHandler;									// The drive must be referenced 
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbAlmServoDrive` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) | `` | Error message from servo drive. Errorcode in s_stHmi. nErrorCode |
| `s_fbAlmRefToLong` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) | `` | The traveling distance is too long at a reference run |
| `s_fbAlmRefRunning` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) | `` | Reference run is active |
| `s_fbAlmNotRef` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) | `` | The drive must be referenced |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfAlmNotRef` | `ITF_AlarmHandler` |
| `p_itfAlmRefRunning` | `ITF_AlarmHandler` |
| `p_itfAlmRefToLong` | `ITF_AlarmHandler` |
| `p_itfAlmServoDrive` | `ITF_AlarmHandler` |
