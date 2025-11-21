[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# CM_ValveAnalog (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/CM_ValveAnalog.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/CM_ValveAnalog.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_bStaInPos` | Property | `BOOL` | |  |
| `p_fActPosition` | Property | `LREAL` | | Get/Set configuration |
| `p_fReqPosition` | Property | `LREAL` | | Get/Set configuration |
| `p_itfAlarms` | Property | `ITF_CM_ValveAnalog_Alarms` | | Gets the interface to the alarms |
| `p_itfConfig` | Property | `ITF_CM_ValveAnalog_Config` | | Gets the interface to the configuration |
| `p_itfHardware` | Property | `ITF_CM_ValveAnalog_Hardware` | | Gets the interface to the hardware |
| `p_itfStatistics` | Property | `ITF_CM_ValveAnalog_Statistics` | | Gets the interface to the Statistics |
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

CM_ValveAnalog is used for controlling a position Valve. This can be a valve with or without position readout.
Several config bits are used to configure the valve and the position feedback signal.
If the feedbacksignal is configured as FALSE, feedbacksignal is simulated as the requested position.
1 corresponding input and 1 corresponding output is defined in the code.
This 1 input and 1 output has to be linked to be able to use them.

## Declaration

```st
(* 
CM_ValveAnalog is used for controlling a position Valve. This can be a valve with or without position readout.
Several config bits are used to configure the valve and the position feedback signal.

If the feedbacksignal is configured as FALSE, feedbacksignal is simulated as the requested position.

1 corresponding input and 1 corresponding output is defined in the code.
This 1 input and 1 output has to be linked to be able to use them.
*)
FUNCTION_BLOCK CM_ValveAnalog EXTENDS CM_Valve_Base IMPLEMENTS ITF_CM_ValveAnalog
VAR
// Config
	s_itfConfig						: ITF_CM_ValveAnalog_Config := s_fbConfig;	// Configuration struct as an interface
	{attribute 'hide'}
	s_fbConfig						: FB_CM_ValveAnalog_Config; 
	
// Statistics
	s_itfStatistics					: ITF_CM_ValveAnalog_Statistics := s_fbStatistics;
	{attribute 'hide'}
	s_fbStatistics					: FB_CM_ValveAnalog_Statistics; 
   
	s_fbAlarms						: FB_CM_ValveAnalog_Alarms;
	s_fbHardware					: FB_CM_ValveAnalog_Hardware;	
	
	{attribute 'hide'}
	s_fReqPosition					: LREAL;
	{attribute 'hide'}
	s_fActPosition					: LREAL;
	
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` | [ITF_CM_ValveAnalog_Config](ITF_CM_ValveAnalog_Config-%28ITF%29-GSBF_Common) | `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` | [FB_CM_ValveAnalog_Config](FB_CM_ValveAnalog_Config-%28POU%29-GSBF_Common) | `` |  |
| `s_itfStatistics` | [ITF_CM_ValveAnalog_Statistics](ITF_CM_ValveAnalog_Statistics-%28ITF%29-GSBF_Common) | `s_fbStatistics` | Statistics |
| `s_fbStatistics` | [FB_CM_ValveAnalog_Statistics](FB_CM_ValveAnalog_Statistics-%28POU%29-GSBF_Common) | `` |  |
| `s_fbAlarms` | [FB_CM_ValveAnalog_Alarms](FB_CM_ValveAnalog_Alarms-%28POU%29-GSBF_Common) | `` |  |
| `s_fbHardware` | [FB_CM_ValveAnalog_Hardware](FB_CM_ValveAnalog_Hardware-%28POU%29-GSBF_Common) | `` |  |
| `s_fReqPosition` | `LREAL` | `` |  |
| `s_fActPosition` | `LREAL` | `` |  |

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
| `p_bStaInPos` | `BOOL` |
| `p_fActPosition` | `LREAL` |
| `p_fReqPosition` | `LREAL` |
| `p_itfAlarms` | `ITF_CM_ValveAnalog_Alarms` |
| `p_itfConfig` | `ITF_CM_ValveAnalog_Config` |
| `p_itfHardware` | `ITF_CM_ValveAnalog_Hardware` |
| `p_itfStatistics` | `ITF_CM_ValveAnalog_Statistics` |
