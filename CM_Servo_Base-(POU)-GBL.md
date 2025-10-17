[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Servo_Base/CM_Servo_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_Servo_Base/CM_Servo_Base.TcPOU)

# CM_Servo_Base (FUNCTION_BLOCK)

## Description

This control module is the base for Servo's.
As input it takes a check for the emergency stop, an option to override and options to disable forward or reverse movements as well as disabling the axis.
As output it gives the status of the servo like if the axis is referenced, if the servo is in position or not, the actual torque, commanded position, speed, acceleration, etc.
Furthermore, it gives to possibility to enable or disable the axis, control the brake, activate master-slave couplings, start movements (relative, absolute, forward, reverse) etc.

## Declaration

```st
(* This control module is the base for Servo's.
As input it takes a check for the emergency stop, an option to override and options to disable forward or reverse movements as well as disabling the axis.
As output it gives the status of the servo like if the axis is referenced, if the servo is in position or not, the actual torque, commanded position, speed, acceleration, etc.
Furthermore, it gives to possibility to enable or disable the axis, control the brake, activate master-slave couplings, start movements (relative, absolute, forward, reverse) etc.
 *)
FUNCTION_BLOCK ABSTRACT CM_Servo_Base EXTENDS CM_Encoder_Base IMPLEMENTS ITF_CM_Servo_Base
VAR_INPUT
	i_bEmrStopOk						: BOOL;												// Emergency stop OK
	i_fOverride							: LREAL;											// Override % for movement 
	i_bDisableForward					: BOOL:=FALSE;										// Forward disabled
	i_bDisableReverse					: BOOL:=FALSE;										// Reverse disabled
	i_bDisableAxis						: BOOL;												// Used for external disableling of axis 
	i_bExtReferenceSignal				: BOOL;												// External reference signal for custom reference methodes
END_VAR
VAR
	//Interfaces to master axis
	s_itfMaster1						: ITF_CM_Encoder_Base;
	s_itfMaster2						: ITF_CM_Encoder_Base;
	s_itfMaster3						: ITF_CM_Encoder_Base;
	s_itfMaster4						: ITF_CM_Encoder_Base;

	// local motion parameters, to be used in motion cmd's 
	s_bPowerAxisEnable					: BOOL;			// Input bit
	s_bAxisPowerOn						: BOOL;			// auxiliary bit: Axis enable cmd 
	s_fReqPosition						: LREAL;		// Requested position at the start of a command

	// ADS/motion functions 
	s_fbPowerAxis						: MC_Power;
	s_fbMoveAbs1						: MC_MoveAbsolute;
	s_fbMoveAbs2						: MC_MoveAbsolute;
	s_fbMoveRelative1					: MC_MoveRelative;
	s_fbMoveRelative2					: MC_MoveRelative;
	s_fbMoveVelocity1					: MC_MoveVelocity;
	s_fbMoveVelocity2					: MC_MoveVelocity;
	s_fbMoveSuperImposed				: MC_MoveSuperImposed;
    s_fbJog								: MC_Jog;
	s_fbHaltAxis						: MC_Halt;
	s_fbStopAxis						: MC_Stop;
	s_fbGearIn							: MC_GearIn;
	s_fbGearInDyn						: MC_GearInDyn;
	s_fbGearInMultiMaster				: MC_GearInMultiMaster;
	s_fbGearOut							: MC_GearOut;
	s_fbSoEResetDrive					: FB_SoEReset;
	
// Config
	s_itfConfigServo_Base				: ITF_CM_Servo_Base_Config := s_fbConfigServo_Base;	// Configuration struct as an interface
	{attribute 'hide'}
	s_fbConfigServo_Base				: FB_CM_Servo_Base_Config;

// Statistics
	s_itfStatisticsServo_Base			: ITF_CM_Base_Statistics := s_fbStatisticsServo_Base;
	{attribute 'hide'}
	s_fbStatisticsServo_Base			: FB_CM_Base_Statistics;
                                     
// Alarms
	s_itfAlarmsServo_Base			: ITF_CM_Servo_Base_Alarms := s_fbAlarmsServo_Base;
	{attribute 'hide'}
	s_fbAlarmsServo_Base			: FB_CM_Servo_Base_Alarms;
	                          
	s_bIgnoreAtPos						: BOOL;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bEmrStopOk` | `BOOL` | `` | Emergency stop OK |
| `i_fOverride` | `LREAL` | `` | Override % for movement |
| `i_bDisableForward` | `BOOL` | `FALSE` | Forward disabled |
| `i_bDisableReverse` | `BOOL` | `FALSE` | Reverse disabled |
| `i_bDisableAxis` | `BOOL` | `` | Used for external disableling of axis |
| `i_bExtReferenceSignal` | `BOOL` | `` | External reference signal for custom reference methodes |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfMaster1` | `ITF_CM_Encoder_Base` | `` | Interfaces to master axis |
| `s_itfMaster2` | `ITF_CM_Encoder_Base` | `` |  |
| `s_itfMaster3` | `ITF_CM_Encoder_Base` | `` |  |
| `s_itfMaster4` | `ITF_CM_Encoder_Base` | `` |  |
| `s_bPowerAxisEnable` | `BOOL` | `` | Input bit |
| `s_bAxisPowerOn` | `BOOL` | `` | auxiliary bit: Axis enable cmd |
| `s_fReqPosition` | `LREAL` | `` | Requested position at the start of a command |
| `s_fbPowerAxis` | `MC_Power` | `` |  |
| `s_fbMoveAbs1` | `MC_MoveAbsolute` | `` |  |
| `s_fbMoveAbs2` | `MC_MoveAbsolute` | `` |  |
| `s_fbMoveRelative1` | `MC_MoveRelative` | `` |  |
| `s_fbMoveRelative2` | `MC_MoveRelative` | `` |  |
| `s_fbMoveVelocity1` | `MC_MoveVelocity` | `` |  |
| `s_fbMoveVelocity2` | `MC_MoveVelocity` | `` |  |
| `s_fbMoveSuperImposed` | `MC_MoveSuperImposed` | `` |  |
| `s_fbJog` | `MC_Jog` | `` |  |
| `s_fbHaltAxis` | `MC_Halt` | `` |  |
| `s_fbStopAxis` | `MC_Stop` | `` |  |
| `s_fbGearIn` | `MC_GearIn` | `` |  |
| `s_fbGearInDyn` | `MC_GearInDyn` | `` |  |
| `s_fbGearInMultiMaster` | `MC_GearInMultiMaster` | `` |  |
| `s_fbGearOut` | `MC_GearOut` | `` |  |
| `s_fbSoEResetDrive` | `FB_SoEReset` | `` |  |
| `s_itfConfigServo_Base` | `ITF_CM_Servo_Base_Config` | `s_fbConfigServo_Base` | Configuration struct as an interface |
| `s_fbConfigServo_Base` | `FB_CM_Servo_Base_Config` | `` |  |
| `s_itfStatisticsServo_Base` | `ITF_CM_Base_Statistics` | `s_fbStatisticsServo_Base` | Statistics |
| `s_fbStatisticsServo_Base` | `FB_CM_Base_Statistics` | `` |  |
| `s_itfAlarmsServo_Base` | `ITF_CM_Servo_Base_Alarms` | `s_fbAlarmsServo_Base` |  |
| `s_fbAlarmsServo_Base` | `FB_CM_Servo_Base_Alarms` | `` |  |
| `s_bIgnoreAtPos` | `BOOL` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Alarms` | `` |
| `_m_CallMCFunctions` | `` |
| `_m_CallMCPower` | `` |
| `_m_Init` | `` |
| `_m_InitInterfaces` | `BOOL;` |
| `_m_Reset` | `` |
| `m_EmrStop` | `` |
| `m_FastTask` | `` |
| `m_GearIn` | `` |
| `m_GearInDyn` | `` |
| `m_GearInDynGearRatio` | `` |
| `m_GearInMultiMaster` | `` |
| `m_GearOut` | `` |
| `m_Halt` | `` |
| `m_Home` | `` |
| `m_Jog` | `` |
| `m_Main` | `` |
| `m_MoveAbsolute` | `` |
| `m_MoveRelative` | `` |
| `m_MoveSuperImposed` | `` |
| `m_MoveVelocity` | `` |
| `m_PowerOff` | `` |
| `m_PowerOn` | `` |
| `m_Stop` | `` |
| `m_UpdateAxisState` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_anActiveCamTables` | `` |
| `p_astCamtableState` | `` |
| `p_bStaAxisPowerOn` | `` |
| `p_bStaInPos` | `` |
| `p_bStaInPositionTolerance` | `` |
| `p_bStaInSynchronizedMotion` | `` |
| `p_bStaReady` | `` |
| `p_eStaCoupleState` | `` |
| `p_fStaActTorque` | `` |
| `p_fStaModuloSetPos` | `` |
| `p_fStaPosDiff` | `` |
| `p_fStaReqPosition` | `` |
| `p_fStaSetAcc` | `` |
| `p_fStaSetJerk` | `` |
| `p_fStaSetPos` | `` |
| `p_fStaSetVelo` | `` |
| `p_nModuloSetTurns` | `` |
