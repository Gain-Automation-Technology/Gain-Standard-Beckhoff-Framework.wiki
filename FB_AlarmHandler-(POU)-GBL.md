[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/FB_AlarmHandler.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/FB_AlarmHandler.TcPOU)

# FB_AlarmHandler (FUNCTION_BLOCK)

## Description

Function to handle all functionality of an alarm, such as setting, resetting, delay time

## Declaration

```st
(*Function to handle all functionality of an alarm, such as setting, resetting, delay time
*)
{attribute 'reflection'} 
FUNCTION_BLOCK FB_AlarmHandler EXTENDS FB_Base IMPLEMENTS ITF_AlarmHandler
VAR_INPUT
	i_bCmdSet				: BOOL;					// Activate message (1 = activate)
	i_stConfig				: ST_AlarmHandler_Config;
	
	i_sMsgVar1				: STRING(c_nMaxMessegeLength);			// 1th aditional alarm variable/text
	i_sMsgVar2				: STRING(c_nMaxMessegeLength);			// 2nd aditional alarm variable/text
	i_sMsgVar3				: STRING(c_nMaxMessegeLength);			// 3rd aditional alarm variable/text
	
	i_itfAlarmCollector		: ITF_AlarmCollector_Connector;
END_VAR
VAR_OUTPUT
	q_bStaActive			: BOOL;		// Alarm is active (1 = active)
	q_bOsrStaActive			: BOOL;
	q_bStaAbortActive		: BOOL;
	q_bStaStopActive		: BOOL;
	q_bStaHoldActive		: BOOL;
	q_bStaSuspendActive		: BOOL;
	q_bStaNoActionActive	: BOOL;
	q_bOsrReset				: BOOL;	
	q_bOsfReset				: BOOL;	
END_VAR
VAR
	s_bAlmActive			: BOOL;
	s_nAlmActivationTime	: T_DCTIME64;//ULINT;
	s_bCmdSet				: BOOL;
	s_bCmdSetUndelayed		: BOOL;
	s_bCmdReset				: BOOL;		// Reset message (1 = reset)
	s_tonAlarmDelay 		: TON;
	s_OsrCmdReset			: R_TRIG;
	s_OsfCmdReset			: F_TRIG;
	s_sMsgVar1				: STRING(c_nMaxMessegeLength);			// 1th aditional alarm variable/text
	s_sMsgVar2				: STRING(c_nMaxMessegeLength);			// 2nd aditional alarm variable/text
	s_sMsgVar3				: STRING(c_nMaxMessegeLength);			// 3rd aditional alarm variable/text
	s_bStaCmdSet			: BOOL;
	s_bStaDisabled			: BOOL;
	
	// Tags for TC eventlogger
	s_fbTcAlarm				: FB_TcAlarm;							// TC alarm handler
	s_fbAlarmInfo			: FB_TcSourceInfo;						// Store alarm info
	s_fbTcSourceInfo		: FB_TcSourceInfo := (guid := TC_EVENT_CLASSES.ecLocation, nId := 0);						// Store location
	s_arrTcEvent_InfoMsgVar	: ARRAY[1..3] OF FB_TcSourceInfo;		// Aditional alarm variable/text
	s_sAlarmTextTranslated 	: STRING;
	s_bInitTCAlarmDone 		: BOOL;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bCmdSet` | `BOOL` | `` | Activate message (1 = activate) |
| `i_stConfig` | [ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL) | `` |  |
| `i_sMsgVar1` | `STRING(c_nMaxMessegeLength)` | `` | 1th aditional alarm variable/text |
| `i_sMsgVar2` | `STRING(c_nMaxMessegeLength)` | `` | 2nd aditional alarm variable/text |
| `i_sMsgVar3` | `STRING(c_nMaxMessegeLength)` | `` | 3rd aditional alarm variable/text |
| `i_itfAlarmCollector` | `ITF_AlarmCollector_Connector` | `` |  |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaActive` | `BOOL` | `` | Alarm is active (1 = active) |
| `q_bOsrStaActive` | `BOOL` | `` |  |
| `q_bStaAbortActive` | `BOOL` | `` |  |
| `q_bStaStopActive` | `BOOL` | `` |  |
| `q_bStaHoldActive` | `BOOL` | `` |  |
| `q_bStaSuspendActive` | `BOOL` | `` |  |
| `q_bStaNoActionActive` | `BOOL` | `` |  |
| `q_bOsrReset` | `BOOL` | `` |  |
| `q_bOsfReset` | `BOOL` | `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bAlmActive` | `BOOL` | `` |  |
| `s_nAlmActivationTime` | `T_DCTIME64` | `` | ULINT; |
| `s_bCmdSet` | `BOOL` | `` |  |
| `s_bCmdSetUndelayed` | `BOOL` | `` |  |
| `s_bCmdReset` | `BOOL` | `` | Reset message (1 = reset) |
| `s_tonAlarmDelay` | `TON` | `` |  |
| `s_OsrCmdReset` | `R_TRIG` | `` |  |
| `s_OsfCmdReset` | `F_TRIG` | `` |  |
| `s_sMsgVar1` | `STRING(c_nMaxMessegeLength)` | `` | 1th aditional alarm variable/text |
| `s_sMsgVar2` | `STRING(c_nMaxMessegeLength)` | `` | 2nd aditional alarm variable/text |
| `s_sMsgVar3` | `STRING(c_nMaxMessegeLength)` | `` | 3rd aditional alarm variable/text |
| `s_bStaCmdSet` | `BOOL` | `` |  |
| `s_bStaDisabled` | `BOOL` | `` |  |
| `s_fbTcAlarm` | `FB_TcAlarm` | `` | TC alarm handler |
| `s_fbAlarmInfo` | `FB_TcSourceInfo` | `` | Store alarm info |
| `s_fbTcSourceInfo` | `FB_TcSourceInfo` | `(guid := TC_EVENT_CLASSES.ecLocation, nId := 0)` | Store location |
| `s_arrTcEvent_InfoMsgVar` | `ARRAY[1..3] OF FB_TcSourceInfo` | `` | Aditional alarm variable/text |
| `s_sAlarmTextTranslated` | `STRING` | `` |  |
| `s_bInitTCAlarmDone` | `BOOL` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_eAlarmSeverity_To_TcEventSeverity` | `TcEventSeverity` |
| `_m_Init` | `` |
| `_m_tcInit` | `BOOL` |
| `_m_tcMain` | `` |
| `m_CmdActivate` | `` |
| `m_CmdReset` | `` |
| `m_CmdSet` | `` |
| `m_Main` | `` |
| `m_tcClear` | `HRESULT` |
| `m_tcCreate` | `HRESULT` |
| `m_tcCreateEx` | `HRESULT` |
| `m_tcRaise` | `HRESULT` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaActive` | `` |
| `p_bStaCmdSet` | `` |
| `p_itfActMsgVar1` | `` |
| `p_itfActMsgVar2` | `` |
| `p_itfActMsgVar3` | `` |
| `p_itfSourceInfo` | `` |
| `p_nActActivationTime` | `` |
| `p_nActID` | `` |
| `p_rstConfig` | `` |
| `p_sActMsgVar1` | `` |
| `p_sActMsgVar2` | `` |
| `p_sActMsgVar3` | `` |
| `p_sStaAlarmTextTranslated` | `STRING` |
