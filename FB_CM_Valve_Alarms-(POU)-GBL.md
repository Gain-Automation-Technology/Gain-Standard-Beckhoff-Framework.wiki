[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Alarms/FB_CM_Valve_Alarms.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Alarms/FB_CM_Valve_Alarms.TcPOU)

# FB_CM_Valve_Alarms (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_CM_Valve_Alarms EXTENDS FB_Base IMPLEMENTS ITF_CM_Valve_Alarms
VAR
	s_fbAlmFeedbackOn			: FB_AlarmHandler;
	s_fbAlmFeedbackOff			: FB_AlarmHandler;
	s_fbAlmFeedbackBothOn		: FB_AlarmHandler;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbAlmFeedbackOn` | `FB_AlarmHandler` | `` |  |
| `s_fbAlmFeedbackOff` | `FB_AlarmHandler` | `` |  |
| `s_fbAlmFeedbackBothOn` | `FB_AlarmHandler` | `` |  |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfAlmFeedbackBothOn` | `` |
| `p_itfAlmFeedbackOff` | `` |
| `p_itfAlmFeedbackOn` | `` |
