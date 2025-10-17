[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/AlarmCollector/FB_AlarmCollector.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/AlarmManagement/AlarmCollector/FB_AlarmCollector.TcPOU)

# FB_AlarmCollector (FUNCTION_BLOCK)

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
| `i_itfAlarmCollector_Parent` | `ITF_AlarmCollector` | `` | Interface to parent alarm collector |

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
| `s_eAlarmState` | [E_Alarm_Severity](E_Alarm_Severity-%28DUT%29-GBL) | `` |  |
| `s_OsrCmdReset` | `R_TRIG` | `` |  |
| `s_OsfCmdReset` | `F_TRIG` | `` |  |
| `s_tpReset` | `TP` | `` |  |
| `s_aitfAlarmHandlerList` | `ARRAY[1..Param_Alarms.c_nMaxHandlersPerCollector] OF ITF_AlarmHandler` | `` | List of AlarmHandlers |
| `s_nAlarmHandlerList_Nr` | `UINT` | `0` |  |
| `s_aitfAlarmCollectorList` | `ARRAY[1..Param_Alarms.c_nMaxChildCollectorsPerCollector] OF ITF_AlarmCollector` | `` | List of AlarmCollectors |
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
| `p_bStaDisabled` | `` |
| `p_bStaRaised` | `` |
| `p_eAlarmState` | `` |
| `p_nStaNrOfAlarmHandlers` | `` |
| `p_raitfAlarmHandlers` | `` |
| `p_stCfgEventEntry` | `` |
