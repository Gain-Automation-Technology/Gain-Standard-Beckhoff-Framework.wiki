[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_CM_Valve_Alarms (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Alarms/FB_CM_Valve_Alarms.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Alarms/FB_CM_Valve_Alarms.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_itfAlmFeedbackBothOn` | Property | `ITF_AlarmHandler` | | Get Alarm |
| `p_itfAlmFeedbackOff` | Property | `ITF_AlarmHandler` | | Get Alarm |
| `p_itfAlmFeedbackOn` | Property | `ITF_AlarmHandler` | | Get Alarm |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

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
| `s_fbAlmFeedbackOn` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) | `` |  |
| `s_fbAlmFeedbackOff` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) | `` |  |
| `s_fbAlmFeedbackBothOn` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) | `` |  |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfAlmFeedbackBothOn` | `ITF_AlarmHandler` |
| `p_itfAlmFeedbackOff` | `ITF_AlarmHandler` |
| `p_itfAlmFeedbackOn` | `ITF_AlarmHandler` |
