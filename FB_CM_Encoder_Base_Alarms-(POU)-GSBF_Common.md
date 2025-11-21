[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_CM_Encoder_Base_Alarms (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_Alarms/FB_CM_Encoder_Base_Alarms.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_Alarms/FB_CM_Encoder_Base_Alarms.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_itfAlmAxis` | Property | `ITF_AlarmHandler` | | Get/Set alarm interface |
| `p_itfAlmServoCommand` | Property | `ITF_AlarmHandler` | | Get/Set alarm interface |
| `p_itfAlmWriteEncoderOffset` | Property | `ITF_AlarmHandler` | | Get/Set alarm interface |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_CM_Encoder_Base_Alarms EXTENDS FB_Base IMPLEMENTS ITF_CM_Encoder_Base_Alarms
VAR
	s_fbAlmAxis							: FB_AlarmHandler;									// Error message from nc axis. Errorcode in s_stHmi. nErrorCode 
	s_fbAlmServoCommand					: FB_AlarmHandler;									// Error function commands 
	s_fbAlmWriteEncoderOffset			: FB_AlarmHandler; 									// Timeout uploading encoder offset
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbAlmAxis` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) | `` | Error message from nc axis. Errorcode in s_stHmi. nErrorCode |
| `s_fbAlmServoCommand` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) | `` | Error function commands |
| `s_fbAlmWriteEncoderOffset` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) | `` | Timeout uploading encoder offset |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfAlmAxis` | `ITF_AlarmHandler` |
| `p_itfAlmServoCommand` | `ITF_AlarmHandler` |
| `p_itfAlmWriteEncoderOffset` | `ITF_AlarmHandler` |
