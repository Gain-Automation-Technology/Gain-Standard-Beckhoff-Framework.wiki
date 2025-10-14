[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve/CM_Valve.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Valve/CM_Valve/CM_Valve.TcPOU)

# CM_Valve (FUNCTION_BLOCK)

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
FUNCTION_BLOCK CM_Valve EXTENDS FB_CM_Base IMPLEMENTS ITF_CM_Valve
VAR_INPUT
	i_stConfig						: ST_CM_Valve_Config;	// Reference to config struct for CM_Valve
END_VAR
VAR_OUTPUT
	q_bStaOn						: BOOL;					// Valve in ON position
	q_bStaOff						: BOOL;					// Valve in OFF position
	q_bStaPosUnknown				: BOOL;					// Valve in unknown position
END_VAR
VAR
	// Commands
	s_bCmdOn						: BOOL;					// Command to go to ON position
	s_bCmdOff						: BOOL;					// Command to go to OFF position
	
	// Local var
	s_bStaEnabled					: BOOL;					// Valve is enabled
	s_bStaOn						: BOOL;					// Valve in ON position
	s_bStaOff						: BOOL;					// Valve in OFF position
	s_bStaReleased					: BOOL;					// Valve in released/unknown position
	s_bStaForce_On					: BOOL;					// Force valve into a ON/OFF postion	
	s_bActForce_State				: BOOL;					// Force state cmd
	
	// Alarms
	s_fbAlmOn						: FB_AlarmHandler;		// Time-out while moving to On position
	s_fbAlmOff						: FB_AlarmHandler;		// Time-out while moving to Off position
	s_fbAlmBothOn					: FB_AlarmHandler;		// both feedback inputs active at the same Time for Off and On
                                                                                                                        
	// IO var                                                
	s_afbDtFeedbackOn				: ARRAY[1..Param_Machine.c_nCmValve_MaxNrOfFeedbacks] OF FB_DigitalInput;		// detect feedback ON
	s_afbDtFeedbackOff				: ARRAY[1..Param_Machine.c_nCmValve_MaxNrOfFeedbacks] OF FB_DigitalInput;		// detect feedback OFF
	s_fbVvOn						: FB_DigitalOutput;		// output control direction ON
	s_fbVvOff						: FB_DigitalOutput;		// output control direction OFF
                                                            
	// Simulation
	s_tonSimFeedbackOn				: TON;					// simulation timer for ON position (with no feedback)
	s_tonSimFeedbackOff				: TON;					// simulation timer for OFF position (with no feedback)
	
	// Statistics
	s_stStatistics					: ST_CM_Valve_Statistics;
	
	// temp vairable
	s_nIndex						: INT;					// For Loop index

END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_stConfig` | [ST_CM_Valve_Config](ST_CM_Valve_Config-%28DUT%29-GBL) | `` | Reference to config struct for CM_Valve |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaOn` | `BOOL` | `` | Valve in ON position |
| `q_bStaOff` | `BOOL` | `` | Valve in OFF position |
| `q_bStaPosUnknown` | `BOOL` | `` | Valve in unknown position |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bCmdOn` | `BOOL` | `` | Command to go to ON position |
| `s_bCmdOff` | `BOOL` | `` | Command to go to OFF position |
| `s_bStaEnabled` | `BOOL` | `` | Valve is enabled |
| `s_bStaOn` | `BOOL` | `` | Valve in ON position |
| `s_bStaOff` | `BOOL` | `` | Valve in OFF position |
| `s_bStaReleased` | `BOOL` | `` | Valve in released/unknown position |
| `s_bStaForce_On` | `BOOL` | `` | Force valve into a ON/OFF postion |
| `s_bActForce_State` | `BOOL` | `` | Force state cmd |
| `s_fbAlmOn` | `FB_AlarmHandler` | `` | Time-out while moving to On position |
| `s_fbAlmOff` | `FB_AlarmHandler` | `` | Time-out while moving to Off position |
| `s_fbAlmBothOn` | `FB_AlarmHandler` | `` | both feedback inputs active at the same Time for Off and On |
| `s_afbDtFeedbackOn` | `ARRAY[1..Param_Machine.c_nCmValve_MaxNrOfFeedbacks] OF FB_DigitalInput` | `` | detect feedback ON |
| `s_afbDtFeedbackOff` | `ARRAY[1..Param_Machine.c_nCmValve_MaxNrOfFeedbacks] OF FB_DigitalInput` | `` | detect feedback OFF |
| `s_fbVvOn` | `FB_DigitalOutput` | `` | output control direction ON |
| `s_fbVvOff` | `FB_DigitalOutput` | `` | output control direction OFF |
| `s_tonSimFeedbackOn` | `TON` | `` | simulation timer for ON position (with no feedback) |
| `s_tonSimFeedbackOff` | `TON` | `` | simulation timer for OFF position (with no feedback) |
| `s_stStatistics` | [ST_CM_Valve_Statistics](ST_CM_Valve_Statistics-%28DUT%29-GBL) | `` | Statistics |
| `s_nIndex` | `INT` | `` | For Loop index |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Alarms` | `` |
| `_m_Init` | `` |
| `_m_Inputs` | `` |
| `_m_Logic` | `` |
| `_m_Outputs` | `` |
| `_m_Statistics` | `` |
| `m_ForceOff` | `` |
| `m_ForceOn` | `` |
| `m_Main` | `` |
| `m_Off` | `` |
| `m_On` | `` |
| `m_Release` | `` |
| `m_StatisticsReset` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_abStaFeedbackOff` | `` |
| `p_abStaFeedbackOn` | `` |
| `p_bStaEnable` | `` |
| `p_bStaPosOff` | `` |
| `p_bStaPosOn` | `` |
| `p_bStaPosReleased` | `` |
| `p_bStaPosUnknown` | `` |
| `p_rstConfig` | `` |
| `p_rstStatistics` | `` |
