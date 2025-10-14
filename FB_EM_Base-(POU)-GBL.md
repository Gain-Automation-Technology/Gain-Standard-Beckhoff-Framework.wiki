[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/3_Equipment_Modules/Base/FB_EM_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/3_Equipment_Modules/Base/FB_EM_Base.TcPOU)

# FB_EM_Base (FUNCTION_BLOCK)

## Declaration

```st
{attribute 'reflection'} 
FUNCTION_BLOCK ABSTRACT FB_EM_Base EXTENDS FB_Base IMPLEMENTS ITF_EM_Base
VAR_INPUT
	i_bReqEnable					: BOOL;			// Request to enable the module
	i_bReqReset						: BOOL;			// Request reset of all alarms etc..
	i_bStaSafetyOk					: BOOL;			// Emergencystops are Ok
	i_bReqSimulationOn				: BOOL := FALSE;		// Request simulation, no hardware used/needed
	i_itfPackML_Parent				: ITF_PackML_Parent;	// Interface to the parent Omac PackML
	i_itfAlarmCollector_Parent		: ITF_AlarmCollector_Connector;	// Interface of the parent alarm collector
END_VAR
VAR_OUTPUT
	q_bStaEnabled 					: BOOL;
// Alarm control
	q_stStaAlarms_CollectedAction	: ST_AlarmCollector_ActionStates; // Collected state of alarm handlers and child alarm collectors
// PackML
	q_stStaPackML					: ST_PackML_Status;
END_VAR
VAR
	s_bStaEnable					: BOOL;

// Hmi connection
	s_itfHmi						: ITF_Hmi_Base;
	s_bAlwManualControl				: BOOL;

// Alarm control
	s_fbAlarmCollector				: FB_AlarmCollector;
	s_stAlarmCollector_Config		: ST_AlarmCollector_Config;
	s_bReqAlarmCollector_Enable		: BOOL := TRUE;
	
// PackML control
	s_fbPackML						: FB_PackML;
		
// Logging
	s_bCmdLogging_OverrideDefaultSeverity	: BOOL;				// Want to change logging severity for this EM only? Set this value to TRUE and...
	s_eLogging_SeverityLocal				: E_LogSeverity;	// Set this to the wanted logging level
	s_eLogging_SeverityDefault				: E_LogSeverity;	// Do not write this variable
	
//Simulation
	s_fbSimulation		: FB_Simulation; // Simulation statusses
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqEnable` | `BOOL` | `` | Request to enable the module |
| `i_bReqReset` | `BOOL` | `` | Request reset of all alarms etc.. |
| `i_bStaSafetyOk` | `BOOL` | `` | Emergencystops are Ok |
| `i_bReqSimulationOn` | `BOOL` | `FALSE` | Request simulation, no hardware used/needed |
| `i_itfPackML_Parent` | `ITF_PackML_Parent` | `` | Interface to the parent Omac PackML |
| `i_itfAlarmCollector_Parent` | `ITF_AlarmCollector_Connector` | `` | Interface of the parent alarm collector |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaEnabled` | `BOOL` | `` |  |
| `q_stStaAlarms_CollectedAction` | [ST_AlarmCollector_ActionStates](ST_AlarmCollector_ActionStates-%28DUT%29-GBL) | `` | Collected state of alarm handlers and child alarm collectors |
| `q_stStaPackML` | [ST_PackML_Status](ST_PackML_Status-%28DUT%29-GBL) | `` | PackML |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bStaEnable` | `BOOL` | `` |  |
| `s_itfHmi` | `ITF_Hmi_Base` | `` | Hmi connection |
| `s_bAlwManualControl` | `BOOL` | `` |  |
| `s_fbAlarmCollector` | `FB_AlarmCollector` | `` | Alarm control |
| `s_stAlarmCollector_Config` | [ST_AlarmCollector_Config](ST_AlarmCollector_Config-%28DUT%29-GBL) | `` |  |
| `s_bReqAlarmCollector_Enable` | `BOOL` | `TRUE` |  |
| `s_fbPackML` | `FB_PackML` | `` | PackML control |
| `s_bCmdLogging_OverrideDefaultSeverity` | `BOOL` | `` | Want to change logging severity for this EM only? Set this value to TRUE and... |
| `s_eLogging_SeverityLocal` | [E_LogSeverity](E_LogSeverity-%28DUT%29-GBL) | `` | Set this to the wanted logging level |
| `s_eLogging_SeverityDefault` | [E_LogSeverity](E_LogSeverity-%28DUT%29-GBL) | `` | Do not write this variable |
| `s_fbSimulation` | `FB_Simulation` | `` | Simulation statusses |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Aborted` | `BOOL // Return state complete when state is ready` |
| `_m_Aborting` | `BOOL // Return state complete when state is ready` |
| `_m_Alarms` | `` |
| `_m_Clearing` | `BOOL // Return state complete when state is ready` |
| `_m_Completed` | `BOOL // Return state complete when state is ready` |
| `_m_Completing` | `BOOL // Return state complete when state is ready` |
| `_m_Execute` | `BOOL // Return state complete when state is ready` |
| `_m_Held` | `BOOL // Return state complete when state is ready` |
| `_m_Holding` | `BOOL // Return state complete when state is ready` |
| `_m_Idle` | `BOOL // Return state complete when state is ready` |
| `_m_Inputs` | `` |
| `_m_Logic` | `` |
| `_m_Modules` | `` |
| `_m_Outputs` | `` |
| `_m_PackML_Logic` | `` |
| `_m_Resetting` | `BOOL // Return state complete when state is ready` |
| `_m_Starting` | `BOOL // Return state complete when state is ready` |
| `_m_Statistics` | `` |
| `_m_Stopped` | `BOOL // Return state complete when state is ready` |
| `_m_Stopping` | `BOOL // Return state complete when state is ready` |
| `_m_Suspended` | `BOOL // Return state complete when state is ready` |
| `_m_Suspending` | `BOOL // Return state complete when state is ready` |
| `_m_Unholding` | `BOOL // Return state complete when state is ready` |
| `_m_Unsuspending` | `BOOL // Return state complete when state is ready` |
| `m_AddHmi` | `` |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaEnable` | `` |
| `p_bStaSimulation_On` | `BOOL` |
| `p_itfAlarmCollector` | `` |
| `p_rstStaPackML` | `REFERENCE TO ST_PackML_Status` |
