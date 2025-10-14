[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Base/FB_CM_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Base/FB_CM_Base.TcPOU)

# FB_CM_Base (FUNCTION_BLOCK)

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
FUNCTION_BLOCK ABSTRACT FB_CM_Base EXTENDS FB_Base IMPLEMENTS ITF_CM_Base
VAR_INPUT
	i_bReqEnable			: BOOL := FALSE;			// Request to enable the module. When not enabled then all actions and alarms are disabled.
	i_bReqReset				: BOOL;						// Request reset of all alarms.
	i_bAlwManualCtrl		: BOOL := FALSE;			// Allow manual control from HMI block
	i_bReqSimulationOn		: BOOL := FALSE;			// Request simulation, no hardware used/needed
	i_itfAlarmCollector_Parent		: ITF_AlarmCollector_Connector;	// Interface of the parent alarm collector
END_VAR
VAR_OUTPUT
	q_bStaEnabled			: BOOL;						// Modules and alarms enabled
// Alarm control
	q_stStaAlarms_CollectedAction	: ST_AlarmCollector_ActionStates;	// Collected state of alarm handlers and child alarm collectors
END_VAR
VAR
	s_bReqResetAlarms		: BOOL;
	s_itfHmi				: ITF_Hmi_Base;
// Alarm control
	s_fbAlarmCollector		: FB_AlarmCollector;
//Simulation
	s_fbSimulation		: FB_Simulation; // Simulation statusses
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqEnable` | `BOOL` | `FALSE` | Request to enable the module. When not enabled then all actions and alarms are disabled. |
| `i_bReqReset` | `BOOL` | `` | Request reset of all alarms. |
| `i_bAlwManualCtrl` | `BOOL` | `FALSE` | Allow manual control from HMI block |
| `i_bReqSimulationOn` | `BOOL` | `FALSE` | Request simulation, no hardware used/needed |
| `i_itfAlarmCollector_Parent` | `ITF_AlarmCollector_Connector` | `` | Interface of the parent alarm collector |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaEnabled` | `BOOL` | `` | Modules and alarms enabled |
| `q_stStaAlarms_CollectedAction` | [ST_AlarmCollector_ActionStates](ST_AlarmCollector_ActionStates-%28DUT%29-GBL) | `` | Collected state of alarm handlers and child alarm collectors |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bReqResetAlarms` | `BOOL` | `` |  |
| `s_itfHmi` | `ITF_Hmi_Base` | `` |  |
| `s_fbAlarmCollector` | `FB_AlarmCollector` | `` | Alarm control |
| `s_fbSimulation` | `FB_Simulation` | `` | Simulation statusses |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Alarms` | `` |
| `_m_Init` | `` |
| `_m_Inputs` | `` |
| `_m_Logic` | `` |
| `_m_Outputs` | `` |
| `_m_Statistics` | `` |
| `m_AddHmi` | `` |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bAlwManualCtrl` | `` |
| `p_bStaEnable` | `` |
| `p_itfAlarmCollector` | `` |
