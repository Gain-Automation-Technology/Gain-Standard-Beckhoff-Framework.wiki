[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_AlarmCollector (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmCollector/FB_AlarmCollector.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/AlarmManagement/AlarmCollector/FB_AlarmCollector.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_bReqEnable` | Input | `BOOL` | | Enable (1 = enabled) |
| `i_bReqReset` | Input | `BOOL` | | Reset message (1 = reset) |
| `i_itfAlarmCollector_Parent` | Input | `ITF_AlarmCollector` | | Interface to parent alarm collector |
| `q_bReqReset` | Output | `BOOL` | |  |
| `q_bOsrReset` | Output | `BOOL` | |  |
| `q_bOsfReset` | Output | `BOOL` | |  |
| `m_AddAlarmCollector` | Method | `BOOL` | | Method to assign a child alarm collector to the list of child alarm collectors at the alarm collector |
| `m_AddAlarmHandler` | Method | `BOOL` | | Method to assign an alarm handler to the list of alarm handlers at the alarm collector |
| `m_CmdClear` | Method | `` | | Methode to clear all the raised alarms |
| `m_GetActiveAlarms` | Method | `UINT` | | Get all alarms with a higher or same severity level as i_eMinSeverity |
| `m_GetCfgEventEntries` | Method | `ARRAY[1..10] OF TcEventEntry` | | Get cfg event entries |
| `m_Main` | Method | `` | | Main method of the Alarm collector |
| `p_bStaDisabled` | Property | `BOOL` | | If true, the alarmcollector is disabled. |
| `p_bStaRaised` | Property | `BOOL` | | An alarm is raised |
| [p_eAlarmState](E_Alarm_Severity-(DUT)-GSBF_Common) | Property | `E_Alarm_Severity` | | Highest active alarm state |
| `p_nStaNrOfAlarmHandlers` | Property | `UINT` | | Actual number of assigned alarm handlers to the list of alarm handlers |
| `p_raitfAlarmHandlers` | Property | `REFERENCE TO ARRAY[1..Param_Alarms.c_nMaxHandlersPerCollector] OF ITF_AlarmHandler` | | Reference to list of interfaces of alarm handlers |
| `p_stCfgEventEntry` | Property | `TcEventEntry` | | Optional. Event entry |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Description

Collects all alarm handlers into a list, Collects all alarm action states of connected alarm handlers and child alarm collectors

## Declaration

```st
(* Collects all alarm handlers into a list, Collects all alarm action states of connected alarm handlers and child alarm collectors
*)
{attribute 'reflection'} 
FUNCTION_BLOCK FB_AlarmCollector EXTENDS FB_BaseExt IMPLEMENTS ITF_AlarmCollector
VAR_INPUT
	i_bReqEnable				: BOOL := TRUE;		// Enable (1 = enabled)
	i_bReqReset					: BOOL;		// Reset message (1 = reset)
	i_itfAlarmCollector_Parent	: ITF_AlarmCollector; // Interface to parent alarm collector
END_VAR
VAR_OUTPUT
	q_bReqReset				: BOOL;
	q_bOsrReset				: BOOL;
	q_bOsfReset				: BOOL;
END_VAR
VAR
	s_bStaRaised			: BOOL;
	s_eAlarmState			: E_Alarm_Severity;
	s_OsrCmdReset			: R_TRIG;
	s_OsfCmdReset			: F_TRIG;
	s_tpReset				: TP;
	
// List of AlarmHandlers
	s_aitfAlarmHandlerList			: ARRAY[1..Param_Alarms.c_nMaxHandlersPerCollector] OF ITF_AlarmHandler;
	s_nAlarmHandlerList_Nr			: UINT := 0;
// List of AlarmCollectors	
	s_aitfAlarmCollectorList		: ARRAY[1..Param_Alarms.c_nMaxChildCollectorsPerCollector] OF ITF_AlarmCollector;
	s_nAlarmCollectorList_Nr		: UINT := 0;
	
	s_stCfgEventEntry				: TcEventEntry;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqEnable` | `BOOL` | `TRUE` | Enable (1 = enabled) |
| `i_bReqReset` | `BOOL` | `` | Reset message (1 = reset) |
| `i_itfAlarmCollector_Parent` | [ITF_AlarmCollector](ITF_AlarmCollector-%28ITF%29-GSBF_Common) | `` | Interface to parent alarm collector |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bReqReset` | `BOOL` | `` |  |
| `q_bOsrReset` | `BOOL` | `` |  |
| `q_bOsfReset` | `BOOL` | `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bStaRaised` | `BOOL` | `` |  |
| `s_eAlarmState` | [E_Alarm_Severity](E_Alarm_Severity-%28DUT%29-GSBF_Common) | `` |  |
| `s_OsrCmdReset` | `R_TRIG` | `` |  |
| `s_OsfCmdReset` | `F_TRIG` | `` |  |
| `s_tpReset` | `TP` | `` |  |
| `s_aitfAlarmHandlerList` | [ARRAY[1..Param_Alarms.c_nMaxHandlersPerCollector] OF ITF_AlarmHandler](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | `` | List of AlarmHandlers |
| `s_nAlarmHandlerList_Nr` | `UINT` | `0` |  |
| `s_aitfAlarmCollectorList` | [ARRAY[1..Param_Alarms.c_nMaxChildCollectorsPerCollector] OF ITF_AlarmCollector](ITF_AlarmCollector-%28ITF%29-GSBF_Common) | `` | List of AlarmCollectors |
| `s_nAlarmCollectorList_Nr` | `UINT` | `0` |  |
| `s_stCfgEventEntry` | `TcEventEntry` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_CmdResetAlarmHandlers` | `BOOL` |
| `_m_Init` | `` |
| `m_AddAlarmCollector` | `BOOL` |
| `m_AddAlarmHandler` | `BOOL` |
| `m_CmdClear` | `` |
| `m_GetActiveAlarms` | `UINT` |
| `m_GetCfgEventEntries` | `ARRAY[1..10] OF TcEventEntry` |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaDisabled` | `BOOL` |
| `p_bStaRaised` | `BOOL` |
| `p_eAlarmState` | `E_Alarm_Severity` |
| `p_nStaNrOfAlarmHandlers` | `UINT` |
| `p_raitfAlarmHandlers` | `REFERENCE TO ARRAY[1..Param_Alarms.c_nMaxHandlersPerCollector] OF ITF_AlarmHandler` |
| `p_stCfgEventEntry` | `TcEventEntry` |
