[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Base/CM_MotorVFD_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Base/CM_MotorVFD_Base.TcPOU)

# CM_MotorVFD_Base (FUNCTION_BLOCK)

## Description

CM_MotorVFD_Lenze_i5xx can be used for motor controlled by Lenze i5xx VFD's (Variable-frequency drive).
This control module needs as input the configuration (ST_CM_MotorVFD_Lenze_i5x_Config) of the motor controlled by the VFD.
The control module gives as output whether the motor is ready, moving in reverse, moving forward, is at standstill and the velocity of the motor.
This control module also gives the possibility to move the motor forwards, in reverse or stop the motor as well as read/write drive parameters and reset/initialize the drive.

## Declaration

```st
(* CM_MotorVFD_Lenze_i5xx can be used for motor controlled by Lenze i5xx VFD's (Variable-frequency drive).
This control module needs as input the configuration (ST_CM_MotorVFD_Lenze_i5x_Config) of the motor controlled by the VFD.
The control module gives as output whether the motor is ready, moving in reverse, moving forward, is at standstill and the velocity of the motor.
This control module also gives the possibility to move the motor forwards, in reverse or stop the motor as well as read/write drive parameters and reset/initialize the drive.
 *)
FUNCTION_BLOCK ABSTRACT CM_MotorVFD_Base EXTENDS FB_CM_MotorDOL_Base IMPLEMENTS ITF_CM_MotorVFD_Base
VAR
	// Config
	s_itfConfig_Base			: ITF_CM_MotorVFD_Base_Config := s_fbConfig_Base;	// Configuration struct as an interface
	{attribute 'hide'}
	s_fbConfig_Base				: FB_CM_MotorVFD_Base_Config;	// Configuration struct as an interface
	// Statusses
	s_bStaMovingFwd				: BOOL;	// Status bit - Motor is running at wanted speed in forward direction
	s_bStaMovingRev				: BOOL;	// Status bit - Motor is running at wanted speed in reverse direction
	s_bStaRunAtVelocity			: BOOL;	// Status bit - Motor is running at wanted speed
	s_bStaStandstill			: BOOL; // Status bit - Speed is equal to zero
	s_bStaReversedDirection		: BOOL; // Status bit - Direction reversed
	s_fActSpeed					: LREAL;
	s_fActVelocity				: LREAL;
	// Commands
	s_bCmdQuickStop				: BOOL; // Command bit - Quick stop
	s_bCmdRun					: BOOL; // Command bit - Run
	s_bCmdJog					: BOOL; // Command bit - Jog
	s_bCmdReverseDirection		: BOOL; // Command bit - Invert direction
	s_fCmdSpeed					: LREAL;
	s_fCmdVelocity				: LREAL;
	
	// Statistics
	s_itfStatistics_Base		: ITF_CM_MotorVFD_Base_Statistics := s_fbStatistics_Base;
	{attribute 'hide'}
	s_fbStatistics_Base			: FB_CM_MotorVFD_Base_Statistics;
	
	// Alarms 
	s_fbAlmReverseNotAllowed	: FB_AlarmHandler; // Warning
	s_fbAlmInvalidVelocity		: FB_AlarmHandler; // Warning
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig_Base` | `ITF_CM_MotorVFD_Base_Config` | `s_fbConfig_Base` | Configuration struct as an interface |
| `s_fbConfig_Base` | `FB_CM_MotorVFD_Base_Config` | `` | Configuration struct as an interface |
| `s_bStaMovingFwd` | `BOOL` | `` | Status bit - Motor is running at wanted speed in forward direction |
| `s_bStaMovingRev` | `BOOL` | `` | Status bit - Motor is running at wanted speed in reverse direction |
| `s_bStaRunAtVelocity` | `BOOL` | `` | Status bit - Motor is running at wanted speed |
| `s_bStaStandstill` | `BOOL` | `` | Status bit - Speed is equal to zero |
| `s_bStaReversedDirection` | `BOOL` | `` | Status bit - Direction reversed |
| `s_fActSpeed` | `LREAL` | `` |  |
| `s_fActVelocity` | `LREAL` | `` |  |
| `s_bCmdQuickStop` | `BOOL` | `` | Command bit - Quick stop |
| `s_bCmdRun` | `BOOL` | `` | Command bit - Run |
| `s_bCmdJog` | `BOOL` | `` | Command bit - Jog |
| `s_bCmdReverseDirection` | `BOOL` | `` | Command bit - Invert direction |
| `s_fCmdSpeed` | `LREAL` | `` |  |
| `s_fCmdVelocity` | `LREAL` | `` |  |
| `s_itfStatistics_Base` | `ITF_CM_MotorVFD_Base_Statistics` | `s_fbStatistics_Base` | Statistics |
| `s_fbStatistics_Base` | `FB_CM_MotorVFD_Base_Statistics` | `` |  |
| `s_fbAlmReverseNotAllowed` | `FB_AlarmHandler` | `` | Warning |
| `s_fbAlmInvalidVelocity` | `FB_AlarmHandler` | `` | Warning |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Alarms` | `` |
| `_m_Init` | `` |
| `_m_InitInterfaces` | `BOOL;` |
| `_m_States` | `` |
| `_m_Statistics` | `` |
| `m_Jog` | `` |
| `m_Main` | `` |
| `m_StartFwd` | `` |
| `m_StartRev` | `` |
| `m_Stop` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaMovingFwd` | `` |
| `p_bStaMovingRev` | `` |
| `p_bStaRunAtVelocity` | `` |
| `p_bStaStandstill` | `` |
| `p_fStaActSpeed` | `` |
