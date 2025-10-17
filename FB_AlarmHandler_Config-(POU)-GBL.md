[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/FB_AlarmHandler_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/FB_AlarmHandler_Config.TcPOU)

# FB_AlarmHandler_Config (FUNCTION_BLOCK)

## Description

Configuration for an alarm handler

## Declaration

```st
(* Configuration for an alarm handler *)
FUNCTION_BLOCK FB_AlarmHandler_Config EXTENDS FB_Base  IMPLEMENTS ITF_AlarmHandler_Config
VAR
	s_bCfgEnable			: BOOL := TRUE;		// Enable of the alarm
	s_tmCfgDelay			: TIME := T#0MS;	// Alarm delay time (T#s)
	s_eCfgSeverity			: E_Alarm_Severity := E_Alarm_Severity.None;	// Alarm serverity.
	s_bCfgAutoReset			: BOOL := FALSE;	// Alarm will reset itself when CmdRaise is inactive
	s_stCfgEventEntry		: TcEventEntry := TC_EVENTS.GBL_TcAlarm.Event;		// Optional. Event entry
	s_nCfgId				: LINT := 0;		// Optional ID for other Hmi's than Twincat
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bCfgEnable` | `BOOL` | `TRUE` | Enable of the alarm |
| `s_tmCfgDelay` | `TIME` | `T#0MS` | Alarm delay time (T#s) |
| `s_eCfgSeverity` | [E_Alarm_Severity](E_Alarm_Severity-%28DUT%29-GBL) | `E_Alarm_Severity.None` | Alarm serverity. |
| `s_bCfgAutoReset` | `BOOL` | `FALSE` | Alarm will reset itself when CmdRaise is inactive |
| `s_stCfgEventEntry` | `TcEventEntry` | `TC_EVENTS.GBL_TcAlarm.Event` | Optional. Event entry |
| `s_nCfgId` | `LINT` | `0` | Optional ID for other Hmi's than Twincat |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bCfgAutoReset` | `` |
| `p_bCfgEnable` | `` |
| `p_eCfgSeverity` | `= 'call'}` |
| `p_nCfgId` | `` |
| `p_stCfgEventEntry` | `` |
| `p_tmCfgDelay` | `` |
