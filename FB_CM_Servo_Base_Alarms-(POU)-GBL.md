[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Servo_Base/_Alarms/FB_CM_Servo_Base_Alarms.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_Servo_Base/_Alarms/FB_CM_Servo_Base_Alarms.TcPOU)

# FB_CM_Servo_Base_Alarms (FUNCTION_BLOCK)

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
| `s_fbAlmNotReady` | `FB_AlarmHandler` | `` | The servo axis is not ready |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfAlmNotReady` | `` |
