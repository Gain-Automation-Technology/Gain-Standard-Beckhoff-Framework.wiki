[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_Alarms/FB_CM_Encoder_Base_Alarms.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_Alarms/FB_CM_Encoder_Base_Alarms.TcPOU)

# FB_CM_Encoder_Base_Alarms (FUNCTION_BLOCK)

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
| `s_fbAlmAxis` | `FB_AlarmHandler` | `` | Error message from nc axis. Errorcode in s_stHmi. nErrorCode |
| `s_fbAlmServoCommand` | `FB_AlarmHandler` | `` | Error function commands |
| `s_fbAlmWriteEncoderOffset` | `FB_AlarmHandler` | `` | Timeout uploading encoder offset |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfAlmAxis` | `` |
| `p_itfAlmServoCommand` | `` |
| `p_itfAlmWriteEncoderOffset` | `` |
