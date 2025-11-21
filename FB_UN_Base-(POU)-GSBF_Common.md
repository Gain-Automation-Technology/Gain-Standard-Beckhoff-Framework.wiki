[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_UN_Base (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/2_Units/Base/FB_UN_Base.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/2_Units/Base/FB_UN_Base.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_bReqEnable` | Input | `BOOL` | |  |
| `i_bReqReset` | Input | `BOOL` | | Reset command, for example, from the FB_AlarmManager |
| `i_bReqSimulationOn` | Input | `BOOL` | | Request simulation, no hardware used/needed |
| `i_itfAlarmManager` | Input | `ITF_AlarmCollector` | | Interface of the alarm list manager |
| `i_stPackML_Command` | Input | `ST_PackML_Command` | |  |
| `i_itfPackML_StatusManager` | Input | `ITF_PackML_StatusManager` | |  |
| `q_bStaEnabled` | Output | `BOOL` | |  |
| `q_stStaPackML` | Output | `ST_PackML_Status` | | PackML |
| `m_AddHmi` | Method | `` | | Method to add HMI.
Returns TRUE if HMI is added. |
| `m_Main` | Method | `` | | Main method of the FB |
| `p_bStaEnable` | Property | `BOOL` | |  |
| `p_bStaSimulation_On` | Property | `BOOL` | |  |
| `p_itfAlarmCollector` | Property | `ITF_AlarmCollector` | | Property to get Alarm Collector status |
| `p_rstStaPackML` | Property | `REFERENCE TO ST_PackML_Status` | |  |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_UN_Base EXTENDS FB_BaseExt IMPLEMENTS ITF_UN_Base
VAR_INPUT
	i_bReqEnable					: BOOL;
	i_bReqReset						: BOOL;					// Reset command, for example, from the FB_AlarmManager
	i_bReqSimulationOn				: BOOL := FALSE;		// Request simulation, no hardware used/needed
	i_itfAlarmManager				: ITF_AlarmCollector;	// Interface of the alarm list manager
	i_stPackML_Command				: ST_PackML_Command; 
	i_itfPackML_StatusManager		: ITF_PackML_StatusManager;
END_VAR
VAR_OUTPUT
	q_bStaEnabled 					: BOOL;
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
	
// PackML control
	s_fbAlarmToPackML				: FB_AlarmToPackML;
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
| `i_bReqEnable` | `BOOL` | `` |  |
| `i_bReqReset` | `BOOL` | `` | Reset command, for example, from the FB_AlarmManager |
| `i_bReqSimulationOn` | `BOOL` | `FALSE` | Request simulation, no hardware used/needed |
| `i_itfAlarmManager` | [ITF_AlarmCollector](ITF_AlarmCollector-%28ITF%29-GSBF_Common) | `` | Interface of the alarm list manager |
| `i_stPackML_Command` | [ST_PackML_Command](ST_PackML_Command-%28DUT%29-GSBF_Common) | `` |  |
| `i_itfPackML_StatusManager` | [ITF_PackML_StatusManager](ITF_PackML_StatusManager-%28ITF%29-GSBF_Common) | `` |  |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaEnabled` | `BOOL` | `` |  |
| `q_stStaPackML` | [ST_PackML_Status](ST_PackML_Status-%28DUT%29-GSBF_Common) | `` | PackML |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bStaEnable` | `BOOL` | `` |  |
| `s_itfHmi` | [ITF_Hmi_Base](ITF_Hmi_Base-%28ITF%29-GSBF_Common) | `` | Hmi connection |
| `s_bAlwManualControl` | `BOOL` | `` |  |
| `s_fbAlarmCollector` | [FB_AlarmCollector](FB_AlarmCollector-%28POU%29-GSBF_Common) | `` | Alarm control |
| `s_fbAlarmToPackML` | [FB_AlarmToPackML](FB_AlarmToPackML-%28POU%29-GSBF_Common) | `` | PackML control |
| `s_fbPackML` | [FB_PackML](FB_PackML-%28POU%29-GSBF_Common) | `` |  |
| `s_bCmdLogging_OverrideDefaultSeverity` | `BOOL` | `` | Want to change logging severity for this EM only? Set this value to TRUE and... |
| `s_eLogging_SeverityLocal` | [E_LogSeverity](E_LogSeverity-%28DUT%29-GSBF_Common) | `` | Set this to the wanted logging level |
| `s_eLogging_SeverityDefault` | [E_LogSeverity](E_LogSeverity-%28DUT%29-GSBF_Common) | `` | Do not write this variable |
| `s_fbSimulation` | [FB_Simulation](FB_Simulation-%28POU%29-GSBF_Common) | `` | Simulation statusses |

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
| `p_bStaEnable` | `BOOL` |
| `p_bStaSimulation_On` | `BOOL` |
| `p_itfAlarmCollector` | `ITF_AlarmCollector` |
| `p_rstStaPackML` | `REFERENCE TO ST_PackML_Status` |
