[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_CM_ValveAnalog_Alarms (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Alarms/FB_CM_ValveAnalog_Alarms.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Alarms/FB_CM_ValveAnalog_Alarms.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_itfAlmFeedbackPosition` | Property | `ITF_AlarmHandler` | | Get Alarm |
| `p_itfAlmNotMoving` | Property | `ITF_AlarmHandler` | | Get Alarm |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_CM_ValveAnalog_Alarms EXTENDS FB_Base IMPLEMENTS ITF_CM_ValveAnalog_Alarms
VAR
	s_fbAlmFeedbackPosition		: FB_AlarmHandler;
	s_fbAlmNotMoving			: FB_AlarmHandler;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbAlmFeedbackPosition` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) | `` |  |
| `s_fbAlmNotMoving` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) | `` |  |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfAlmFeedbackPosition` | `ITF_AlarmHandler` |
| `p_itfAlmNotMoving` | `ITF_AlarmHandler` |
