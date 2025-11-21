[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# CM_MotorDol_AF (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_AnalogPositionFeedback/CM_MotorDol_AF.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_AnalogPositionFeedback/CM_MotorDol_AF.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_stConfig_AF` | Input | `ST_CM_MotorDol_AF_Config` | | Configuration |
| `q_bStaInPosition` | Output | `BOOL` | | Motor is in position (and standing still) |
| `q_fStaPosition` | Output | `LREAL` | | Motor position |
| `m_Main` | Method | `` | | Main method of the Control Module |
| `m_MoveToPosition` | Method | `` | | Move the motor to a specific position 
Returns TRUE if motor is in requested position |
| `m_SetPosition` | Method | `` | | Set the actual position of the motor.
Formula: fOffset = Actual hardware position - i_fActPosition 
Returns TRUE if offset is written to the configuration struct. |
| `m_Stop` | Method | `` | | Stop the motor.
Returns TRUE if motor has stopped. |
| `p_bStaInPosition` | Property | `BOOL` | | Property that returns BOOLEAN whether the motor is in position or not |
| `p_fStaPosition` | Property | `LREAL` | | Property that returns LREAL with the position of the motor |
| `p_rstConfigAF` | Property | `REFERENCE TO ST_CM_MotorDol_AF_Config` | | Property that returns reference to the motors configuration (ST_CM_MotorDol_AF_Config) |
| `m_StartFwd` | Method | `` | CM_Motor_Base | Start moving the motor forward.
Returns TRUE when motor is running forward |
| `m_StartRev` | Method | `` | CM_Motor_Base | Start moving the motor in reverse
Returns TRUE if motor is running in reverse |
| `m_AddHmi` | Method | `ITF_Hmi_Base` | FB_CM_Base | Method to add HMI.
Returns TRUE if HMI is added. |
| `p_itfAlarms` | Property | `ITF_CM_MotorDol_Alarms` | CM_MotorDol | Gets the interface to the alarms |
| `p_itfConfig` | Property | `ITF_CM_MotorDol_Config` | CM_MotorDol | Gets the interface to the configuration |
| `p_itfHardware` | Property | `ITF_CM_MotorDol_Hardware` | CM_MotorDol | Gets the interface to the hardware |
| `p_itfStatistics` | Property | `ITF_CM_Motor_Base_Statistics` | CM_MotorDol | Gets the interface to the Statistics |
| `p_bStaReady` | Property | `BOOL` | CM_Motor_Base | Get a BOOLEAN indicating whether the motor is ready or not |
| `p_bStaRunningFwd` | Property | `BOOL` | CM_Motor_Base | Get a BOOLEAN indicating whether the motor is moving forward or not |
| `p_bStaRunningRev` | Property | `BOOL` | CM_Motor_Base | Get a BOOLEAN indicating whether the motor is moving in reverse or not |
| `p_bStaStandstill` | Property | `BOOL` | CM_Motor_Base | Get a BOOLEAN indicating whether the motor is in standstill or not |
| `p_bAlwManualCtrl` | Property | `bool` | FB_CM_Base | Get 'Allow Manual Control'  status |
| `p_bStaEnable` | Property | `BOOL` | FB_CM_Base | Get 'Enabled'  status |
| `p_eAlarmState` | Property | `E_Alarm_Severity` | FB_CM_Base | Highest active alarm state |
| `p_itfAlarmCollector` | Property | `ITF_AlarmCollector` | FB_CM_Base | Status of the Alarm Collector |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Description

CM_MotorDol_AF is used for controlling Direct On Line (DOL) motors with analog position feedback.
This control module needs as input the configuration (ST_CM_MotorDol_AF_Config) of the motor with analog feedback.
In this configuration the configuration for the motor itself can be set (ST_CM_MotorDol_Config), analog input configuration, etc.
The control module gives as output whether the motor is in position or not and the position itself.
This control module also gives the possibility to move the motor to a specific position.

## Declaration

```st
(* CM_MotorDol_AF is used for controlling Direct On Line (DOL) motors with analog position feedback.
This control module needs as input the configuration (ST_CM_MotorDol_AF_Config) of the motor with analog feedback.
In this configuration the configuration for the motor itself can be set (ST_CM_MotorDol_Config), analog input configuration, etc.
The control module gives as output whether the motor is in position or not and the position itself.
This control module also gives the possibility to move the motor to a specific position.
 *)
FUNCTION_BLOCK CM_MotorDol_AF EXTENDS CM_MotorDol IMPLEMENTS ITF_CM_MotorDol_AF
VAR_INPUT
	i_stConfig_AF				: ST_CM_MotorDol_AF_Config;	// Configuration	
END_VAR
VAR_OUTPUT
	q_bStaInPosition			: BOOL;		// Motor is in position (and standing still)
	q_fStaPosition				: LREAL;	// Motor position
END_VAR

VAR
	// timers and timer values 
	s_tonDeltaPosCheck_Interval	: TON;
	
	
	// Alarms 
	s_fbAlmNotInPosition		: FB_AlarmHandler;
	s_fbAlmFeedbackPosition		: FB_AlarmHandler;
	s_fbAlmSoftLimitFwd			: FB_AlarmHandler;
	s_fbAlmSoftLimitRev			: FB_AlarmHandler;
	
	// Values
	s_fDeltaPos				: LREAL;
	s_fPrevPosition			: LREAL;
	// Commands
	s_bCmdMoveToPosition	: BOOL;
	s_fCmdPosition			: LREAL;
	// Statusses
	s_fActPosition			: LREAL;
	                    	
	// IO var
	s_fbActPosition			: FB_AnalogInput;  // Actual position of the motor
	
	// Simulation
	s_fSimValActPos			: LREAL; // Simulated actual position
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_stConfig_AF` | [ST_CM_MotorDol_AF_Config](ST_CM_MotorDol_AF_Config-%28DUT%29-GSBF_Common) | `` | Configuration |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaInPosition` | `BOOL` | `` | Motor is in position (and standing still) |
| `q_fStaPosition` | `LREAL` | `` | Motor position |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_tonDeltaPosCheck_Interval` | `TON` | `` | timers and timer values |
| `s_fbAlmNotInPosition` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) | `` |  |
| `s_fbAlmFeedbackPosition` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) | `` |  |
| `s_fbAlmSoftLimitFwd` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) | `` |  |
| `s_fbAlmSoftLimitRev` | [FB_AlarmHandler](FB_AlarmHandler-%28POU%29-GSBF_Common) | `` |  |
| `s_fDeltaPos` | `LREAL` | `` | Values |
| `s_fPrevPosition` | `LREAL` | `` |  |
| `s_bCmdMoveToPosition` | `BOOL` | `` | Commands |
| `s_fCmdPosition` | `LREAL` | `` |  |
| `s_fActPosition` | `LREAL` | `` | Statusses |
| `s_fbActPosition` | [FB_AnalogInput](FB_AnalogInput-%28POU%29-GSBF_Common) | `` | Actual position of the motor |
| `s_fSimValActPos` | `LREAL` | `` | Simulated actual position |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Alarms` | `` |
| `_m_Inputs` | `` |
| `_m_Logic` | `` |
| `_m_MoveToPos` | `` |
| `_m_Outputs` | `` |
| `m_Main` | `` |
| `m_MoveToPosition` | `` |
| `m_SetPosition` | `` |
| `m_Stop` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaInPosition` | `BOOL` |
| `p_fStaPosition` | `LREAL` |
| `p_rstConfigAF` | `REFERENCE TO ST_CM_MotorDol_AF_Config` |
