[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# CM_Valve_Base (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve_Base/CM_Valve_Base.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve_Base/CM_Valve_Base.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `m_Off` | Method | `` | | Switch the valve off. 
Returns TRUE if Valvue is in OFF position |
| `m_On` | Method | `` | | Switch the valve on. 
Returns TRUE IF Valvue is in ON position. |
| `m_Release` | Method | `` | | Release the valve, the commands s_bCmdOn and s_bCmdOff will both be set to FALSE. 
 Returns TRUE if valve is in released or unknown position |
| `p_bStaPosOff` | Property | `BOOL` | | Get the status of the valve when in OFF position. Returns TRUE when valve in OFF position, return FALSE when valve is not in OFF Position |
| `p_bStaPosOn` | Property | `BOOL` | | Get the status of the valve when in ON position. Returns TRUE when valve in ON position, return FALSE when valve is not in ON Position |
| `p_bStaPosReleased` | Property | `BOOL` | | Get the status of the valve when released. Returns TRUE when valve is released, return FALSE when valve is not released |
| `m_AddHmi` | Method | `ITF_Hmi_Base` | FB_CM_Base | Method to add HMI.
Returns TRUE if HMI is added. |
| `m_Main` | Method | `` | FB_CM_Base | Main method of the FB |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_bAlwManualCtrl` | Property | `bool` | FB_CM_Base | Get 'Allow Manual Control'  status |
| `p_bStaEnable` | Property | `BOOL` | FB_CM_Base | Get 'Enabled'  status |
| `p_eAlarmState` | Property | `E_Alarm_Severity` | FB_CM_Base | Highest active alarm state |
| `p_itfAlarmCollector` | Property | `ITF_AlarmCollector` | FB_CM_Base | Status of the Alarm Collector |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Description

CM_Valve is used for controlling a Valve. This can be a single valve as wel as bistable valve.
Several config bits are used to configure the valve and the 2 feedbacksignals.
If the feedbacksignals are configured as FALSE, feedbacksignals are simulated trough a timer.
2 corresponding inputs and 2 corresponding outputs are defined in the code.
These 2 inputs and 2 outputs has to be linked to be able to use them.

## Declaration

```st
(* 
CM_Valve is used for controlling a Valve. This can be a single valve as wel as bistable valve.
Several config bits are used to configure the valve and the 2 feedbacksignals.
If the feedbacksignals are configured as FALSE, feedbacksignals are simulated trough a timer.

2 corresponding inputs and 2 corresponding outputs are defined in the code.
These 2 inputs and 2 outputs has to be linked to be able to use them.
*)
FUNCTION_BLOCK ABSTRACT CM_Valve_Base EXTENDS FB_CM_Base IMPLEMENTS ITF_CM_Valve_Base
VAR
// Config
	s_itfConfig_Base				: ITF_CM_Valve_Base_Config := s_fbConfig_Base;	// Configuration struct as an interface
	{attribute 'hide'}
	s_fbConfig_Base					: FB_CM_Valve_Base_Config; 

// Statistics
	s_itfStatistics_Base			: ITF_CM_Valve_Base_Statistics := s_fbStatistics_Base;
	{attribute 'hide'}
	s_fbStatistics_Base				: FB_CM_Valve_Base_Statistics; 
	
// Statuses
	s_bStaOn						: BOOL;	// Valve in ON position
	s_bStaOff						: BOOL;	// Valve in OFF position
	s_bStaReleased					: BOOL;	// Valve in released/unknown position
	
// Commands
	s_bCmdOn						: BOOL;	// Command to go to ON position
	s_bCmdOff						: BOOL;	// Command to go to OFF position
	
	s_bCmdOutput_On					: BOOL; // Command to set the output to ON state
	s_bCmdOutput_Off				: BOOL; // Command to set the output to OFF state
	
// Timers
	s_tonBiStableDelayOn			: TON; // Timer for bi stable output delay ON
	s_tonBiStableDelayOff			: TON; // Timer for bi stable output delay OFF
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig_Base` | [ITF_CM_Valve_Base_Config](ITF_CM_Valve_Base_Config-%28ITF%29-GSBF_Common) | `s_fbConfig_Base` | Configuration struct as an interface |
| `s_fbConfig_Base` | [FB_CM_Valve_Base_Config](FB_CM_Valve_Base_Config-%28POU%29-GSBF_Common) | `` |  |
| `s_itfStatistics_Base` | [ITF_CM_Valve_Base_Statistics](ITF_CM_Valve_Base_Statistics-%28ITF%29-GSBF_Common) | `s_fbStatistics_Base` | Statistics |
| `s_fbStatistics_Base` | [FB_CM_Valve_Base_Statistics](FB_CM_Valve_Base_Statistics-%28POU%29-GSBF_Common) | `` |  |
| `s_bStaOn` | `BOOL` | `` | Valve in ON position |
| `s_bStaOff` | `BOOL` | `` | Valve in OFF position |
| `s_bStaReleased` | `BOOL` | `` | Valve in released/unknown position |
| `s_bCmdOn` | `BOOL` | `` | Command to go to ON position |
| `s_bCmdOff` | `BOOL` | `` | Command to go to OFF position |
| `s_bCmdOutput_On` | `BOOL` | `` | Command to set the output to ON state |
| `s_bCmdOutput_Off` | `BOOL` | `` | Command to set the output to OFF state |
| `s_tonBiStableDelayOn` | `TON` | `` | Timer for bi stable output delay ON |
| `s_tonBiStableDelayOff` | `TON` | `` | Timer for bi stable output delay OFF |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Init` | `` |
| `_m_InitInterfaces` | `BOOL` |
| `_m_Logic` | `` |
| `_m_States` | `` |
| `_m_Statistics` | `` |
| `m_Off` | `` |
| `m_On` | `` |
| `m_Release` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaPosOff` | `BOOL` |
| `p_bStaPosOn` | `BOOL` |
| `p_bStaPosReleased` | `BOOL` |
