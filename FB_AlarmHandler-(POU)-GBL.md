[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/FB_AlarmHandler.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/FB_AlarmHandler.TcPOU)

# FB_AlarmHandler (FUNCTION_BLOCK)

## Description

Function to handle all functionality of an alarm, such as setting, resetting, delay time

## Declaration

```st
(*Function to handle all functionality of an alarm, such as setting, resetting, delay time*)
{attribute 'reflection'} 
FUNCTION_BLOCK FB_AlarmHandler EXTENDS FB_BaseExt IMPLEMENTS ITF_AlarmHandler
VAR_INPUT
	i_bCmdRaise				: BOOL;		// True: Raise message after delay time
	i_sMessage				: STRING(Param_Alarms.c_nMaxMessageLength);	// Aditional alarm variable/text
	i_itfAlarmCollector		: ITF_AlarmCollector;	// Connection to alarm collector
END_VAR
VAR
	// Config
	{atribute 'hide'}
	s_fbConfig				: FB_AlarmHandler_Config;	// Configuration struct as an function block
	
	s_itfConfig				: ITF_AlarmHandler_Config := s_fbConfig;
	
	s_aistExtensions		: ARRAY[1..Param_Alarms.c_nMaxNumberHandlerExtentions] OF ITF_AlarmHandlerExtension;
	s_nNrOfExtensions		: UINT;	//Actual number of extensions
	
	s_fbTcAlarm				: FB_TcAlarm;
	s_stEventEntry			: TcEventEntry;
	s_itfAlarmCollector		: ITF_AlarmCollector;	
	
	s_sEventText			: STRING(Param_Alarms.c_nMaxMessageLength);			// 1th aditional alarm variable/text
	s_tonRaiseDelay	 		: TON;
	s_bStaRaising			: BOOL;	// To identify if this alarm can be cleared.
	s_bStaClearing			: BOOL; // to identify is the alarm is being cleared.
	s_bInitAlarmDone		: BOOL;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bCmdRaise` | `BOOL` | `` | True: Raise message after delay time |
| `i_sMessage` | `STRING(Param_Alarms.c_nMaxMessageLength)` | `` | Aditional alarm variable/text |
| `i_itfAlarmCollector` | `ITF_AlarmCollector` | `` | Connection to alarm collector |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbConfig` | `FB_AlarmHandler_Config` | `` | Configuration struct as an function block |
| `s_itfConfig` | `ITF_AlarmHandler_Config` | `s_fbConfig` |  |
| `s_aistExtensions` | `ARRAY[1..Param_Alarms.c_nMaxNumberHandlerExtentions] OF ITF_AlarmHandlerExtension` | `` |  |
| `s_nNrOfExtensions` | `UINT` | `` | Actual number of extensions |
| `s_fbTcAlarm` | `FB_TcAlarm` | `` |  |
| `s_stEventEntry` | `TcEventEntry` | `` |  |
| `s_itfAlarmCollector` | `ITF_AlarmCollector` | `` |  |
| `s_sEventText` | `STRING(Param_Alarms.c_nMaxMessageLength)` | `` | 1th aditional alarm variable/text |
| `s_tonRaiseDelay` | `TON` | `` |  |
| `s_bStaRaising` | `BOOL` | `` | To identify if this alarm can be cleared. |
| `s_bStaClearing` | `BOOL` | `` | to identify is the alarm is being cleared. |
| `s_bInitAlarmDone` | `BOOL` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_InitAlarm` | `BOOL;` |
| `m_AddExtension` | `BOOL` |
| `m_CmdClear` | `` |
| `m_CmdRaise` | `` |
| `m_Main` | `` |
| `m_Update` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaClearable` | `` |
| `p_bStaEnabled` | `` |
| `p_bStaRaised` | `` |
| `p_eAlarmState` | `` |
| `p_itfAlarmCollector` | `` |
| `p_itfConfig` | `` |
| `p_sEventText` | `` |
| `p_stIpSourceInfo` | `` |
| `p_tmTimeCleared` | `` |
| `p_tmTimeRaised` | `` |
