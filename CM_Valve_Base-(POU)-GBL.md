[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve_Base/CM_Valve_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Valve/CM_Valve_Base/CM_Valve_Base.TcPOU)

# CM_Valve_Base (FUNCTION_BLOCK)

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
| `s_itfConfig_Base` | `ITF_CM_Valve_Base_Config` | `s_fbConfig_Base` | Configuration struct as an interface |
| `s_fbConfig_Base` | `FB_CM_Valve_Base_Config` | `` |  |
| `s_itfStatistics_Base` | `ITF_CM_Valve_Base_Statistics` | `s_fbStatistics_Base` | Statistics |
| `s_fbStatistics_Base` | `FB_CM_Valve_Base_Statistics` | `` |  |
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
| `_m_InitInterfaces` | `BOOL;` |
| `_m_Logic` | `` |
| `_m_States` | `` |
| `_m_Statistics` | `` |
| `m_Off` | `` |
| `m_On` | `` |
| `m_Release` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaPosOff` | `` |
| `p_bStaPosOn` | `` |
| `p_bStaPosReleased` | `` |
