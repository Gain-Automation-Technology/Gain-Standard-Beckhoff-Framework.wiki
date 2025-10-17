[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Alarms/FB_CM_MotorDol_Alarms.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Alarms/FB_CM_MotorDol_Alarms.TcPOU)

# FB_CM_MotorDol_Alarms (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_CM_MotorDol_Alarms EXTENDS FB_Base IMPLEMENTS ITF_CM_MotorDol_Alarms
VAR
    s_fbAlmThermal		 				: FB_AlarmHandler;
    s_fbAlmFeedbackFwd					: FB_AlarmHandler;
    s_fbAlmFeedbackRev					: FB_AlarmHandler;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbAlmThermal` | `FB_AlarmHandler` | `` |  |
| `s_fbAlmFeedbackFwd` | `FB_AlarmHandler` | `` |  |
| `s_fbAlmFeedbackRev` | `FB_AlarmHandler` | `` |  |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfAlmFeedbackFwd` | `` |
| `p_itfAlmFeedbackRev` | `` |
| `p_itfAlmThermal` | `` |
