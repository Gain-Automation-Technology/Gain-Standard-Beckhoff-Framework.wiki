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
FUNCTION_BLOCK FB_AlarmCollector EXTENDS FB_Base IMPLEMENTS ITF_AlarmCollector_Connector, ITF_AlarmCollector
VAR_INPUT
	i_bReqEnable		: BOOL;					// Enable (1 = enabled)
	i_bReqReset			: BOOL;					// Reset message (1 = reset)
	i_itfAlarmCollector_Parent				: ITF_AlarmCollector_Connector; // Interface to parent alarm collector
	i_stConfig			: ST_AlarmCollector_Config;
END_VAR
VAR_OUTPUT
	q_stStaAlarms_CollectedAction			: ST_AlarmCollector_ActionStates;
	q_stStaAlarms_CollectedActionSubstituted: ST_AlarmCollector_ActionStates;
	q_stStaAlarms_CollectedActionToPackML	: ST_AlarmCollector_ActionStates;
	q_astList			: ARRAY[1..Param_Alarms.c_nMaxNrOfListEntries] OF ST_AlarmManager_ListEntry;
	q_bStaAlarmActive	: BOOL;
	q_bReqReset			: BOOL;
	q_bOsrReset			: BOOL;
	q_bOsfReset			: BOOL;
END_VAR
VAR
	s_bReqReset				: BOOL;
	s_nIndex				: UINT;
	s_bStaAlarmActive		: BOOL;
	s_nIndexList			: UINT;
	s_astList_Build			: ARRAY[1..Param_Alarms.c_nMaxNrOfListEntries] OF ST_AlarmManager_ListEntry;
	s_OsrCmdReset			: R_TRIG;
	s_OsfCmdReset			: F_TRIG;

	s_stStaAlarmCollected			: ST_AlarmCollectedState;		// Statusses of collected alarms

// List of AlarmHandlers	
	s_aitfAlarmHandlerList			: ARRAY[1..c_nMaxHandlersPerCollector] OF ITF_AlarmHandler;
	s_nAlarmHandlerList_Nr			: UINT := 0;
// List of AlarmCollectors	
	s_aitfAlarmCollectorList		: ARRAY[1..c_nMaxChildCollectorsPerCollector] OF ITF_AlarmCollector;
	s_nAlarmCollectorList_Nr		: UINT := 0;
	
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqEnable` | `BOOL` | `` | Enable (1 = enabled) |
| `i_bReqReset` | `BOOL` | `` | Reset message (1 = reset) |
| `i_itfAlarmCollector_Parent` | `ITF_AlarmCollector_Connector` | `` | Interface to parent alarm collector |
| `i_stConfig` | [ST_AlarmCollector_Config](ST_AlarmCollector_Config-%28DUT%29-GBL) | `` |  |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_stStaAlarms_CollectedAction` | [ST_AlarmCollector_ActionStates](ST_AlarmCollector_ActionStates-%28DUT%29-GBL) | `` |  |
| `q_stStaAlarms_CollectedActionSubstituted` | [ST_AlarmCollector_ActionStates](ST_AlarmCollector_ActionStates-%28DUT%29-GBL) | `` |  |
| `q_stStaAlarms_CollectedActionToPackML` | [ST_AlarmCollector_ActionStates](ST_AlarmCollector_ActionStates-%28DUT%29-GBL) | `` |  |
| `q_astList` | `ARRAY[1..Param_Alarms.c_nMaxNrOfListEntries] OF ST_AlarmManager_ListEntry` | `` |  |
| `q_bStaAlarmActive` | `BOOL` | `` |  |
| `q_bReqReset` | `BOOL` | `` |  |
| `q_bOsrReset` | `BOOL` | `` |  |
| `q_bOsfReset` | `BOOL` | `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bReqReset` | `BOOL` | `` |  |
| `s_nIndex` | `UINT` | `` |  |
| `s_bStaAlarmActive` | `BOOL` | `` |  |
| `s_nIndexList` | `UINT` | `` |  |
| `s_astList_Build` | `ARRAY[1..Param_Alarms.c_nMaxNrOfListEntries] OF ST_AlarmManager_ListEntry` | `` |  |
| `s_OsrCmdReset` | `R_TRIG` | `` |  |
| `s_OsfCmdReset` | `F_TRIG` | `` |  |
| `s_stStaAlarmCollected` | [ST_AlarmCollectedState](ST_AlarmCollectedState-%28DUT%29-GBL) | `` | Statusses of collected alarms |
| `s_aitfAlarmHandlerList` | `ARRAY[1..c_nMaxHandlersPerCollector] OF ITF_AlarmHandler` | `` | List of AlarmHandlers |
| `s_nAlarmHandlerList_Nr` | `UINT` | `0` |  |
| `s_aitfAlarmCollectorList` | `ARRAY[1..c_nMaxChildCollectorsPerCollector] OF ITF_AlarmCollector` | `` | List of AlarmCollectors |
| `s_nAlarmCollectorList_Nr` | `UINT` | `0` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_AddAlarmToList` | `BOOL` |
| `_m_CmdResetAlarmCollectors` | `BOOL` |
| `_m_CmdResetAlarmHandlers` | `BOOL` |
| `_m_Init` | `` |
| `_m_SubstituteAction` | `` |
| `_m_SubstituteActions` | `BOOL` |
| `m_AddAlarmCollector` | `BOOL` |
| `m_AddAlarmHandler` | `BOOL` |
| `m_CmdReset` | `` |
| `m_Main` | `` |
| `m_UpdateStateByAlarmHandler` | `BOOL` |
| `m_UpdateStateByChildAlarmCollector` | `BOOL` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaDisabled` | `` |
| `p_itfAlarmHandlers` | `` |
| `p_nStaNrOfAlarmHandlers` | `` |
| `p_rstConfig` | `` |
| `p_stStaAlarmCollectedState` | `` |
