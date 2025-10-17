[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_AnalogPositionFeedback/CM_MotorDol_AF.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_AnalogPositionFeedback/CM_MotorDol_AF.TcPOU)

# CM_MotorDol_AF (FUNCTION_BLOCK)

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
| `i_stConfig_AF` | [ST_CM_MotorDol_AF_Config](ST_CM_MotorDol_AF_Config-%28DUT%29-GBL) | `` | Configuration |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaInPosition` | `BOOL` | `` | Motor is in position (and standing still) |
| `q_fStaPosition` | `LREAL` | `` | Motor position |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_tonDeltaPosCheck_Interval` | `TON` | `` | timers and timer values |
| `s_fbAlmNotInPosition` | `FB_AlarmHandler` | `` |  |
| `s_fbAlmFeedbackPosition` | `FB_AlarmHandler` | `` |  |
| `s_fbAlmSoftLimitFwd` | `FB_AlarmHandler` | `` |  |
| `s_fbAlmSoftLimitRev` | `FB_AlarmHandler` | `` |  |
| `s_fDeltaPos` | `LREAL` | `` | Values |
| `s_fPrevPosition` | `LREAL` | `` |  |
| `s_bCmdMoveToPosition` | `BOOL` | `` | Commands |
| `s_fCmdPosition` | `LREAL` | `` |  |
| `s_fActPosition` | `LREAL` | `` | Statusses |
| `s_fbActPosition` | `FB_AnalogInput` | `` | Actual position of the motor |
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
| `p_bStaInPosition` | `` |
| `p_fStaPosition` | `` |
| `p_rstConfigAF` | `` |
