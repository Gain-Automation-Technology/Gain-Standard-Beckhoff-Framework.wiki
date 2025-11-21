[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# CM_Motor_Base (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/CM_Motor_Base.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/CM_Motor_Base.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `m_StartFwd` | Method | `` | | Start moving the motor forward.
Returns TRUE when motor is running forward |
| `m_StartRev` | Method | `` | | Start moving the motor in reverse
Returns TRUE if motor is running in reverse |
| `m_Stop` | Method | `` | | Stop the motor. 
Returns TRUE if motor has stopped. |
| `p_bStaReady` | Property | `BOOL` | | Get a BOOLEAN indicating whether the motor is ready or not |
| `p_bStaRunningFwd` | Property | `BOOL` | | Get a BOOLEAN indicating whether the motor is moving forward or not |
| `p_bStaRunningRev` | Property | `BOOL` | | Get a BOOLEAN indicating whether the motor is moving in reverse or not |
| `p_bStaStandstill` | Property | `BOOL` | | Get a BOOLEAN indicating whether the motor is in standstill or not |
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

CM_MotorDol is used for controlling Direct On Line (DOL) motors.
This control module needs as input the configuration (ST_CM_MotorDol_Config) of the motor.
In this configuration the different configurations of the digital inputs and outputs can be set, as well as multiple delays and whether there are thermal contacts or feedback contacts available.
The control module gives as output whether the motor is ready, moving in reverse, moving forward or is at standstill.
This control module also gives the possibility to move the motor forwards, in reverse or stop the motor.

## Declaration

```st
(* CM_MotorDol is used for controlling Direct On Line (DOL) motors.
This control module needs as input the configuration (ST_CM_MotorDol_Config) of the motor.
In this configuration the different configurations of the digital inputs and outputs can be set, as well as multiple delays and whether there are thermal contacts or feedback contacts available.
The control module gives as output whether the motor is ready, moving in reverse, moving forward or is at standstill.
This control module also gives the possibility to move the motor forwards, in reverse or stop the motor.
 *)
FUNCTION_BLOCK ABSTRACT CM_Motor_Base EXTENDS FB_CM_Base IMPLEMENTS ITF_CM_Motor_Base
VAR_INPUT
END_VAR
VAR
	// Config
	s_itfConfig_Base				: ITF_CM_Motor_Base_Config;	// Configuration struct as an interface
	{attribute 'hide'}
	s_fbConfig_Base					: FB_CM_Motor_Base_Config;

	// Statistics
	s_itfStatistics_Base			: ITF_CM_Motor_Base_Statistics;
	{attribute 'hide'}
	s_fbStatistics_Base				: FB_CM_Motor_Base_Statistics;
	
	// timers and timer values 
	s_tofForwardBusy				: TOF;		// Delay before starting Reverse direction 
	s_tofReverseBusy				: TOF;		// Delay before starting Forward direction 
	s_tonStartDelayFwd				: TON;		// Delay before starting Fwd
	s_tonStartDelayRev				: TON;		// Delay before starting Rev
	s_tonOutputStartDelay			: TON;		// Delay on at output signal 'start'
	                            	
	// Commands                 	
	s_bCmdFwd						: BOOL;
	s_bCmdRev						: BOOL;
	                        		
	s_bCmdOutput_Start				: BOOL;	// Command to set the output 'Start' to true
	s_bCmdOutput_Fwd				: BOOL;	// Command to set the output 'Forward' to true
	s_bCmdOutput_Rev				: BOOL;	// Command to set the output 'Reverse' to true
	                        		
	// Statusses            		
	s_bStaReady						: BOOL;
	s_bStaRunningFwd				: BOOL;
	s_bStaRunningRev				: BOOL;
	s_bStaStandstill				: BOOL;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig_Base` | [ITF_CM_Motor_Base_Config](ITF_CM_Motor_Base_Config-%28ITF%29-GSBF_Common) | `` | Configuration struct as an interface |
| `s_fbConfig_Base` | [FB_CM_Motor_Base_Config](FB_CM_Motor_Base_Config-%28POU%29-GSBF_Common) | `` |  |
| `s_itfStatistics_Base` | [ITF_CM_Motor_Base_Statistics](ITF_CM_Motor_Base_Statistics-%28ITF%29-GSBF_Common) | `` | Statistics |
| `s_fbStatistics_Base` | [FB_CM_Motor_Base_Statistics](FB_CM_Motor_Base_Statistics-%28POU%29-GSBF_Common) | `` |  |
| `s_tofForwardBusy` | `TOF` | `` | Delay before starting Reverse direction |
| `s_tofReverseBusy` | `TOF` | `` | Delay before starting Forward direction |
| `s_tonStartDelayFwd` | `TON` | `` | Delay before starting Fwd |
| `s_tonStartDelayRev` | `TON` | `` | Delay before starting Rev |
| `s_tonOutputStartDelay` | `TON` | `` | Delay on at output signal 'start' |
| `s_bCmdFwd` | `BOOL` | `` | Commands |
| `s_bCmdRev` | `BOOL` | `` |  |
| `s_bCmdOutput_Start` | `BOOL` | `` | Command to set the output 'Start' to true |
| `s_bCmdOutput_Fwd` | `BOOL` | `` | Command to set the output 'Forward' to true |
| `s_bCmdOutput_Rev` | `BOOL` | `` | Command to set the output 'Reverse' to true |
| `s_bStaReady` | `BOOL` | `` | Statusses |
| `s_bStaRunningFwd` | `BOOL` | `` |  |
| `s_bStaRunningRev` | `BOOL` | `` |  |
| `s_bStaStandstill` | `BOOL` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Init` | `` |
| `_m_InitInterfaces` | `BOOL` |
| `_m_Logic` | `` |
| `_m_States` | `` |
| `_m_Statistics` | `` |
| `m_StartFwd` | `` |
| `m_StartRev` | `` |
| `m_Stop` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaReady` | `BOOL` |
| `p_bStaRunningFwd` | `BOOL` |
| `p_bStaRunningRev` | `BOOL` |
| `p_bStaStandstill` | `BOOL` |
