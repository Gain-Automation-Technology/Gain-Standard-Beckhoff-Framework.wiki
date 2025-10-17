[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_Base/CM_MotorDol_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_Base/CM_MotorDol_Base.TcPOU)

# CM_MotorDol_Base (FUNCTION_BLOCK)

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
FUNCTION_BLOCK ABSTRACT CM_MotorDol_Base EXTENDS FB_CM_Base IMPLEMENTS ITF_CM_MotorDol_Base
VAR_INPUT
END_VAR
VAR
	// Config
	s_itfConfig_Base				: ITF_CM_MotorDol_Base_Config;	// Configuration struct as an interface
	{attribute 'hide'}
	s_fbConfig_Base					: FB_CM_MotorDol_Base_Config;

	// Statistics
	s_itfStatistics_Base			: ITF_CM_MotorDol_Base_Statistics;
	{attribute 'hide'}
	s_fbStatistics_Base				: FB_CM_MotorDol_Base_Statistics;
	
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
| `s_itfConfig_Base` | `ITF_CM_MotorDol_Base_Config` | `` | Configuration struct as an interface |
| `s_fbConfig_Base` | `FB_CM_MotorDol_Base_Config` | `` |  |
| `s_itfStatistics_Base` | `ITF_CM_MotorDol_Base_Statistics` | `` | Statistics |
| `s_fbStatistics_Base` | `FB_CM_MotorDol_Base_Statistics` | `` |  |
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
| `_m_InitInterfaces` | `BOOL;` |
| `_m_Logic` | `` |
| `_m_States` | `` |
| `_m_Statistics` | `` |
| `m_StartFwd` | `` |
| `m_StartRev` | `` |
| `m_Stop` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaReady` | `` |
| `p_bStaRunningFwd` | `` |
| `p_bStaRunningRev` | `` |
| `p_bStaStandstill` | `` |
