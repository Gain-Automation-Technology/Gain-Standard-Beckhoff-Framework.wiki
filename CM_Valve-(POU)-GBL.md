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
FUNCTION_BLOCK CM_Valve EXTENDS CM_Valve_Base IMPLEMENTS ITF_CM_Valve
VAR
// Config
	s_itfConfig						: ITF_CM_Valve_Config := s_fbConfig;	// Configuration struct as an interface
	{attribute 'hide'}
	s_fbConfig						: FB_CM_Valve_Config; 
	
// Statistics
	s_itfStatistics					: ITF_CM_Valve_Statistics := s_fbStatistics;
	{attribute 'hide'}
	s_fbStatistics					: FB_CM_Valve_Statistics; 
   
	s_fbAlarms						: FB_CM_Valve_Alarms;
	s_fbHardware					: FB_CM_Valve_Hardware;
 
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` | `ITF_CM_Valve_Config` | `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` | `FB_CM_Valve_Config` | `` |  |
| `s_itfStatistics` | `ITF_CM_Valve_Statistics` | `s_fbStatistics` | Statistics |
| `s_fbStatistics` | `FB_CM_Valve_Statistics` | `` |  |
| `s_fbAlarms` | `FB_CM_Valve_Alarms` | `` |  |
| `s_fbHardware` | `FB_CM_Valve_Hardware` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Alarms` | `` |
| `_m_Init` | `` |
| `_m_InitInterfaces` | `BOOL;` |
| `_m_Inputs` | `` |
| `_m_Outputs` | `` |
| `_m_States` | `` |
| `_m_Statistics` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfAlarms` | `` |
| `p_itfConfig` | `` |
| `p_itfHardware` | `` |
| `p_itfStatistics` | `` |
