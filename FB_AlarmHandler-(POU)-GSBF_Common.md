[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_AlarmHandler (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/FB_AlarmHandler.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/FB_AlarmHandler.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_bCmdRaise` | Input | `BOOL` | | True: Raise message after delay time |
| `i_sMessage` | Input | `STRING(Param_Alarms.c_nMaxMessageLength)` | | Aditional alarm variable/text |
| `i_itfAlarmCollector` | Input | `ITF_AlarmCollector` | | Connection to alarm collector |
| `m_AddExtension` | Method | `BOOL` | | Add a extension to the alarm handler
Returns TRUE when extension is added or is already added
Returns FALSE when extension buffer is full |
| `m_CmdClear` | Method | `` | | Methode to reset the alarm |
| `m_CmdRaise` | Method | `` | | Methode to set the alarm with optional message texts, with adjustable delay time |
| `m_Main` | Method | `` | | Main method of the Alarm handler |
| `m_Update` | Method | `` | | Set value |
| `p_bStaClearable` | Property | `BOOL` | | Alarm can be cleared |
| `p_bStaEnabled` | Property | `BOOL` | | Alarm is enabled |
| `p_bStaRaised` | Property | `BOOL` | | Alarm is raised |
| [p_eAlarmState](E_Alarm_Severity-(DUT)-GSBF_Common) | Property | `E_Alarm_Severity` | | Active alarm state |
| `p_itfAlarmCollector` | Property | `ITF_AlarmCollector` | | Gets the interface to the configuration |
| `p_itfConfig` | Property | `ITF_AlarmHandler_Config` | | Gets the interface to the configuration |
| `p_sEventText` | Property | `STRING(255)` | | Additional event text of the alarm |
| `p_stIpSourceInfo` | Property | `I_TcSourceInfo` | | Interface to the alarm source |
| `p_tmTimeCleared` | Property | `LTIME` | | Tiime when alarm is cleared |
| `p_tmTimeRaised` | Property | `LTIME` | | Time when alarm is raised |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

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
| `i_itfAlarmCollector` | [ITF_AlarmCollector](ITF_AlarmCollector-%28ITF%29-GSBF_Common) | `` | Connection to alarm collector |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbConfig` | [FB_AlarmHandler_Config](FB_AlarmHandler_Config-%28POU%29-GSBF_Common) | `` | Configuration struct as an function block |
| `s_itfConfig` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | `s_fbConfig` |  |
| `s_aistExtensions` | [ARRAY[1..Param_Alarms.c_nMaxNumberHandlerExtentions] OF ITF_AlarmHandlerExtension](ITF_AlarmHandlerExtension-%28ITF%29-GSBF_Common) | `` |  |
| `s_nNrOfExtensions` | `UINT` | `` | Actual number of extensions |
| `s_fbTcAlarm` | `FB_TcAlarm` | `` |  |
| `s_stEventEntry` | `TcEventEntry` | `` |  |
| `s_itfAlarmCollector` | [ITF_AlarmCollector](ITF_AlarmCollector-%28ITF%29-GSBF_Common) | `` |  |
| `s_sEventText` | `STRING(Param_Alarms.c_nMaxMessageLength)` | `` | 1th aditional alarm variable/text |
| `s_tonRaiseDelay` | `TON` | `` |  |
| `s_bStaRaising` | `BOOL` | `` | To identify if this alarm can be cleared. |
| `s_bStaClearing` | `BOOL` | `` | to identify is the alarm is being cleared. |
| `s_bInitAlarmDone` | `BOOL` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_InitAlarm` | `BOOL` |
| `m_AddExtension` | `BOOL` |
| `m_CmdClear` | `` |
| `m_CmdRaise` | `` |
| `m_Main` | `` |
| `m_Update` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaClearable` | `BOOL` |
| `p_bStaEnabled` | `BOOL` |
| `p_bStaRaised` | `BOOL` |
| `p_eAlarmState` | `E_Alarm_Severity` |
| `p_itfAlarmCollector` | `ITF_AlarmCollector` |
| `p_itfConfig` | `ITF_AlarmHandler_Config` |
| `p_sEventText` | `STRING(255)` |
| `p_stIpSourceInfo` | `I_TcSourceInfo` |
| `p_tmTimeCleared` | `LTIME` |
| `p_tmTimeRaised` | `LTIME` |
