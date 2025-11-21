[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# CM_Valve (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/CM_Valve.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/CM_Valve.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_itfAlarms` | Property | `ITF_CM_Valve_Alarms` | | Gets the interface to the alarms |
| `p_itfConfig` | Property | `ITF_CM_Valve_Config` | | Gets the interface to the configuration |
| `p_itfHardware` | Property | `ITF_CM_Valve_Hardware` | | Gets the interface to the hardware |
| `p_itfStatistics` | Property | `ITF_CM_Valve_Statistics` | | Gets the interface to the Statistics |
| `m_Off` | Method | `` | CM_Valve_Base | Switch the valve off. 
Returns TRUE if Valvue is in OFF position |
| `m_On` | Method | `` | CM_Valve_Base | Switch the valve on. 
Returns TRUE IF Valvue is in ON position. |
| `m_Release` | Method | `` | CM_Valve_Base | Release the valve, the commands s_bCmdOn and s_bCmdOff will both be set to FALSE. 
 Returns TRUE if valve is in released or unknown position |
| `m_AddHmi` | Method | `ITF_Hmi_Base` | FB_CM_Base | Method to add HMI.
Returns TRUE if HMI is added. |
| `m_Main` | Method | `` | FB_CM_Base | Main method of the FB |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_bStaPosOff` | Property | `BOOL` | CM_Valve_Base | Get the status of the valve when in OFF position. Returns TRUE when valve in OFF position, return FALSE when valve is not in OFF Position |
| `p_bStaPosOn` | Property | `BOOL` | CM_Valve_Base | Get the status of the valve when in ON position. Returns TRUE when valve in ON position, return FALSE when valve is not in ON Position |
| `p_bStaPosReleased` | Property | `BOOL` | CM_Valve_Base | Get the status of the valve when released. Returns TRUE when valve is released, return FALSE when valve is not released |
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
| `s_itfConfig` | [ITF_CM_Valve_Config](ITF_CM_Valve_Config-%28ITF%29-GSBF_Common) | `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` | [FB_CM_Valve_Config](FB_CM_Valve_Config-%28POU%29-GSBF_Common) | `` |  |
| `s_itfStatistics` | [ITF_CM_Valve_Statistics](ITF_CM_Valve_Statistics-%28ITF%29-GSBF_Common) | `s_fbStatistics` | Statistics |
| `s_fbStatistics` | [FB_CM_Valve_Statistics](FB_CM_Valve_Statistics-%28POU%29-GSBF_Common) | `` |  |
| `s_fbAlarms` | [FB_CM_Valve_Alarms](FB_CM_Valve_Alarms-%28POU%29-GSBF_Common) | `` |  |
| `s_fbHardware` | [FB_CM_Valve_Hardware](FB_CM_Valve_Hardware-%28POU%29-GSBF_Common) | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Alarms` | `` |
| `_m_Init` | `` |
| `_m_InitInterfaces` | `BOOL` |
| `_m_Inputs` | `` |
| `_m_Outputs` | `` |
| `_m_States` | `` |
| `_m_Statistics` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfAlarms` | `ITF_CM_Valve_Alarms` |
| `p_itfConfig` | `ITF_CM_Valve_Config` |
| `p_itfHardware` | `ITF_CM_Valve_Hardware` |
| `p_itfStatistics` | `ITF_CM_Valve_Statistics` |
