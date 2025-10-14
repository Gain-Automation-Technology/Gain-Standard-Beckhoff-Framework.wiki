[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol.TcPOU)

# CM_MotorDol (FUNCTION_BLOCK)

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
FUNCTION_BLOCK CM_MotorDol EXTENDS FB_CM_Base IMPLEMENTS ITF_CM_MotorDol
VAR_INPUT
	i_stConfig					: ST_CM_MotorDol_Config;	// Reference to configuration of CM_MotorDol
END_VAR
VAR_OUTPUT
	q_bStaReady					: BOOL;		// Motor is ready to move 
	q_bStaRunningFwd			: BOOL;		// Motor is moving forward 
	q_bStaRunningRev			: BOOL;		// Motor is moving reverse 
	q_bStaStandstill			: BOOL;		// Motor is not moving
END_VAR
VAR
	// timers and timer values 
	s_tonFbMotorTimeOutFeedback	: TON;
	s_tonFbMotorReadyDelay		: TON;
	s_tofForwardBusy			: TOF;		// delay before starting Reverse direction 
	s_tofReverseBusy			: TOF;		// delay before starting Forward direction 
	s_tonStartDelayFwd			: TON;		// delay before starting Fwd
	s_tonStartDelayRev			: TON;		// delay before starting Rev
	s_tonOutputStartDelay		: TON;		// delay on at output signal 'start'
	
	// Alarms 
	s_fbAlmThermal			: FB_AlarmHandler; // The digital input Thermal Ok is inactive and the CM is enabled and the configuration bThermalContactAvailable is active.
	s_fbAlmFeedback			: FB_AlarmHandler; // The digital input Feedback Forward is not active in time while the motor is commanded to run in forward direction or the digital input Feedback Reverse is not active in time while the motor is commanded to run in reverse direction and the CM is enabled and the configuration bFeedbackContactAvailable is active.
	s_fbAlmEndSwitchFwd		: FB_AlarmHandler; // The digital input End Switch Forward is active while the motor is commanded to run in forward direction and the CM is enabled.
	s_fbAlmEndSwitchRev		: FB_AlarmHandler; // The digital input End Switch Reverse is active while the motor is commanded to run in reverse direction and the CM is enabled.

 
	// Commands
	s_bCmdFwd				: BOOL;
	s_bCmdRev				: BOOL;
	// Statusses
	s_bStaReady				: BOOL;
	s_bStaRunningFwd		: BOOL;
	s_bStaRunningRev		: BOOL;
	s_bStaStandstill		: BOOL;
	
	s_bAlwRunFwd			: BOOL;
	s_bAlwRunRev			: BOOL;
	
	// Statistics
	s_stStatistics				: ST_CM_MotorDol_Statistics;
	
	// IO var 
	s_fbThThermOk		: FB_DigitalInput;  // Input feedback motor thermal ok
	s_fbFbForward		: FB_DigitalInput;	// Input feedback direction motor forward
	s_fbFbReverse		: FB_DigitalInput;	// Input feedback direction motor reverse 
	s_fbEndSwitchFwd	: FB_DigitalInput;  // Input end switch motor running forward
	s_fbEndSwitchRev	: FB_DigitalInput;  // Input end switch motor running reverse
	s_fbStart			: FB_DigitalOutput;	// Output control motor start 
	s_fbForward			: FB_DigitalOutput;	// Output control direction motor forward 
	s_fbReverse			: FB_DigitalOutput;	// Output control direction motor reverse 
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_stConfig` | [ST_CM_MotorDol_Config](ST_CM_MotorDol_Config-%28DUT%29-GBL) | `` | Reference to configuration of CM_MotorDol |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaReady` | `BOOL` | `` | Motor is ready to move |
| `q_bStaRunningFwd` | `BOOL` | `` | Motor is moving forward |
| `q_bStaRunningRev` | `BOOL` | `` | Motor is moving reverse |
| `q_bStaStandstill` | `BOOL` | `` | Motor is not moving |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_tonFbMotorTimeOutFeedback` | `TON` | `` | timers and timer values |
| `s_tonFbMotorReadyDelay` | `TON` | `` |  |
| `s_tofForwardBusy` | `TOF` | `` | delay before starting Reverse direction |
| `s_tofReverseBusy` | `TOF` | `` | delay before starting Forward direction |
| `s_tonStartDelayFwd` | `TON` | `` | delay before starting Fwd |
| `s_tonStartDelayRev` | `TON` | `` | delay before starting Rev |
| `s_tonOutputStartDelay` | `TON` | `` | delay on at output signal 'start' |
| `s_fbAlmThermal` | `FB_AlarmHandler` | `` | The digital input Thermal Ok is inactive and the CM is enabled and the configuration bThermalContactAvailable is active. |
| `s_fbAlmFeedback` | `FB_AlarmHandler` | `` | The digital input Feedback Forward is not active in time while the motor is commanded to run in forward direction or the digital input Feedback Reverse is not active in time while the motor is commanded to run in reverse direction and the CM is enabled and the configuration bFeedbackContactAvailable is active. |
| `s_fbAlmEndSwitchFwd` | `FB_AlarmHandler` | `` | The digital input End Switch Forward is active while the motor is commanded to run in forward direction and the CM is enabled. |
| `s_fbAlmEndSwitchRev` | `FB_AlarmHandler` | `` | The digital input End Switch Reverse is active while the motor is commanded to run in reverse direction and the CM is enabled. |
| `s_bCmdFwd` | `BOOL` | `` | Commands |
| `s_bCmdRev` | `BOOL` | `` |  |
| `s_bStaReady` | `BOOL` | `` | Statusses |
| `s_bStaRunningFwd` | `BOOL` | `` |  |
| `s_bStaRunningRev` | `BOOL` | `` |  |
| `s_bStaStandstill` | `BOOL` | `` |  |
| `s_bAlwRunFwd` | `BOOL` | `` |  |
| `s_bAlwRunRev` | `BOOL` | `` |  |
| `s_stStatistics` | [ST_CM_MotorDol_Statistics](ST_CM_MotorDol_Statistics-%28DUT%29-GBL) | `` | Statistics |
| `s_fbThThermOk` | `FB_DigitalInput` | `` | Input feedback motor thermal ok |
| `s_fbFbForward` | `FB_DigitalInput` | `` | Input feedback direction motor forward |
| `s_fbFbReverse` | `FB_DigitalInput` | `` | Input feedback direction motor reverse |
| `s_fbEndSwitchFwd` | `FB_DigitalInput` | `` | Input end switch motor running forward |
| `s_fbEndSwitchRev` | `FB_DigitalInput` | `` | Input end switch motor running reverse |
| `s_fbStart` | `FB_DigitalOutput` | `` | Output control motor start |
| `s_fbForward` | `FB_DigitalOutput` | `` | Output control direction motor forward |
| `s_fbReverse` | `FB_DigitalOutput` | `` | Output control direction motor reverse |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Alarms` | `` |
| `_m_Init` | `` |
| `_m_Inputs` | `` |
| `_m_Logic` | `` |
| `_m_Outputs` | `` |
| `_m_Statistics` | `` |
| `m_Main` | `` |
| `m_StartFwd` | `` |
| `m_StartRev` | `` |
| `m_StatisticsReset` | `` |
| `m_Stop` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaEnable` | `` |
| `p_bStaMovingFwd` | `` |
| `p_bStaMovingRev` | `` |
| `p_bStaReady` | `` |
| `p_bStaStandstill` | `` |
| `p_rstConfig` | `` |
| `p_rstStatistics` | `` |
