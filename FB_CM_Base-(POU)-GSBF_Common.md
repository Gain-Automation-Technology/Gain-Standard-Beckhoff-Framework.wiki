[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_CM_Base (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Base/FB_CM_Base.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Base/FB_CM_Base.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_bReqEnable` | Input | `BOOL` | | Request to enable the module. When not enabled then all actions and alarms are disabled. |
| `i_bReqReset` | Input | `BOOL` | | Request reset of all alarms. |
| `i_bAlwManualCtrl` | Input | `BOOL` | | Allow manual control from HMI block |
| `i_bReqSimulation` | Input | `BOOL` | | Request simulation, no hardware used/needed |
| `i_itfAlarmCollector_Parent` | Input | `ITF_AlarmCollector` | | Interface of the parent alarm collector |
| `m_AddHmi` | Method | `` | | Method to add HMI.
Returns TRUE if HMI is added. |
| `m_Main` | Method | `` | | Main method of the FB |
| `p_bAlwManualCtrl` | Property | `bool` | | Get 'Allow Manual Control'  status |
| `p_bStaEnable` | Property | `BOOL` | | Get 'Enabled'  status |
| [p_eAlarmState](E_Alarm_Severity-(DUT)-GSBF_Common) | Property | `E_Alarm_Severity` | | Highest active alarm state |
| `p_itfAlarmCollector` | Property | `ITF_AlarmCollector` | | Status of the Alarm Collector |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Description

This functionblock is the base for the Control Modules (CM). 
With this functionblock, the modules and alarms can be enabled. 
It also gives the possibility to reset the alarms and to allow manual control from a HMI Block. 
Also, the requested mode of operation for the Control Module is taken as an input. 
Finally, the function indicates whether the Module is enabled or disabled.

## Declaration

```st
(* This functionblock is the base for the Control Modules (CM). 
With this functionblock, the modules and alarms can be enabled. 
It also gives the possibility to reset the alarms and to allow manual control from a HMI Block. 
Also, the requested mode of operation for the Control Module is taken as an input. 
Finally, the function indicates whether the Module is enabled or disabled. *)
FUNCTION_BLOCK ABSTRACT FB_CM_Base EXTENDS FB_BaseExt IMPLEMENTS ITF_CM_Base
VAR_INPUT
	i_bReqEnable			: BOOL := FALSE;			// Request to enable the module. When not enabled then all actions and alarms are disabled.
	i_bReqReset				: BOOL;						// Request reset of all alarms.
	i_bAlwManualCtrl		: BOOL := FALSE;			// Allow manual control from HMI block
	i_bReqSimulation		: BOOL := FALSE;			// Request simulation, no hardware used/needed
	i_itfAlarmCollector_Parent		: ITF_AlarmCollector;	// Interface of the parent alarm collector
END_VAR
VAR
	s_bReqResetAlarms		: BOOL;
	s_bReqSimulation		: BOOL;
	s_itfHmi				: ITF_Hmi_Base;
// Config
	s_itfConfig_CmBase		: ITF_CM_Base_Config := s_fbConfig_CmBase;
	{attribute 'hide'}
	s_fbConfig_CmBase		: FB_CM_Base_Config;
// Statistics
	s_itfStatistics_CmBase	: ITF_CM_Base_Statistics := s_fbStatistics_CmBase;
	{attribute 'hide'}
	s_fbStatistics_CmBase	: FB_CM_Base_Statistics;
// Alarm control
	s_fbAlarmCollector		: FB_AlarmCollector;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqEnable` | `BOOL` | `FALSE` | Request to enable the module. When not enabled then all actions and alarms are disabled. |
| `i_bReqReset` | `BOOL` | `` | Request reset of all alarms. |
| `i_bAlwManualCtrl` | `BOOL` | `FALSE` | Allow manual control from HMI block |
| `i_bReqSimulation` | `BOOL` | `FALSE` | Request simulation, no hardware used/needed |
| `i_itfAlarmCollector_Parent` | [ITF_AlarmCollector](ITF_AlarmCollector-%28ITF%29-GSBF_Common) | `` | Interface of the parent alarm collector |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bReqResetAlarms` | `BOOL` | `` |  |
| `s_bReqSimulation` | `BOOL` | `` |  |
| `s_itfHmi` | [ITF_Hmi_Base](ITF_Hmi_Base-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfConfig_CmBase` | [ITF_CM_Base_Config](ITF_CM_Base_Config-%28ITF%29-GSBF_Common) | `s_fbConfig_CmBase` | Config |
| `s_fbConfig_CmBase` | [FB_CM_Base_Config](FB_CM_Base_Config-%28POU%29-GSBF_Common) | `` |  |
| `s_itfStatistics_CmBase` | [ITF_CM_Base_Statistics](ITF_CM_Base_Statistics-%28ITF%29-GSBF_Common) | `s_fbStatistics_CmBase` | Statistics |
| `s_fbStatistics_CmBase` | [FB_CM_Base_Statistics](FB_CM_Base_Statistics-%28POU%29-GSBF_Common) | `` |  |
| `s_fbAlarmCollector` | [FB_AlarmCollector](FB_AlarmCollector-%28POU%29-GSBF_Common) | `` | Alarm control |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Alarms` | `` |
| `_m_InitInterfaces` | `BOOL` |
| `_m_Inputs` | `` |
| `_m_Logic` | `` |
| `_m_Outputs` | `` |
| `_m_States` | `` |
| `_m_Statistics` | `` |
| `m_AddHmi` | `` |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bAlwManualCtrl` | `bool` |
| `p_bStaEnable` | `BOOL` |
| `p_eAlarmState` | `E_Alarm_Severity` |
| `p_itfAlarmCollector` | `ITF_AlarmCollector` |
