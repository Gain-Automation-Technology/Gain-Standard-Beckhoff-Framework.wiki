[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_AlarmHandler_Config (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/FB_AlarmHandler_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/FB_AlarmHandler_Config.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_bCfgAutoReset` | Property | `BOOL` | | If true, the alarm will reset itself when CmdRaise is inactive. |
| `p_bCfgEnable` | Property | `BOOL` | | If true, the alarm is enabled. |
| [p_eCfgSeverity](E_Alarm_Severity-(DUT)-GSBF_Common) | Property | `E_Alarm_Severity` | |  |
| `p_nCfgId` | Property | `LINT` | | Optional event Id |
| `p_stCfgEventEntry` | Property | `TcEventEntry` | | Optional. Event entry |
| `p_tmCfgDelay` | Property | `TIME` | | Alarm delay time |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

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
	s_stCfgEventEntry		: TcEventEntry := TC_EVENTS.GSBF_TcAlarm.Event;		// Optional. Event entry
	s_nCfgId				: LINT := 0;		// Optional ID for other Hmi's than Twincat
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bCfgEnable` | `BOOL` | `TRUE` | Enable of the alarm |
| `s_tmCfgDelay` | `TIME` | `T#0MS` | Alarm delay time (T#s) |
| `s_eCfgSeverity` | [E_Alarm_Severity](E_Alarm_Severity-%28DUT%29-GSBF_Common) | `E_Alarm_Severity.None` | Alarm serverity. |
| `s_bCfgAutoReset` | `BOOL` | `FALSE` | Alarm will reset itself when CmdRaise is inactive |
| `s_stCfgEventEntry` | `TcEventEntry` | `TC_EVENTS.GSBF_TcAlarm.Event` | Optional. Event entry |
| `s_nCfgId` | `LINT` | `0` | Optional ID for other Hmi's than Twincat |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bCfgAutoReset` | `BOOL` |
| `p_bCfgEnable` | `BOOL` |
| `p_eCfgSeverity` | `E_Alarm_Severity` |
| `p_nCfgId` | `LINT` |
| `p_stCfgEventEntry` | `TcEventEntry` |
| `p_tmCfgDelay` | `TIME` |
