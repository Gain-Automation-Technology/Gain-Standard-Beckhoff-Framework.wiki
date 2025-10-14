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
FUNCTION_BLOCK CM_Servo_Base EXTENDS CM_Encoder IMPLEMENTS ITF_CM_ServoBase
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
	s_iMaster1							: ITF_CM_Encoder;
	s_iMaster2							: ITF_CM_Encoder;
	s_iMaster3							: ITF_CM_Encoder;
	s_iMaster4							: ITF_CM_Encoder;
	
	// I/O 
	s_DtReference						: FB_DigitalInput; 		// Reference switch 

	
	//Brake control
	s_bForceLockBrake					: BOOL;
	s_bForceUnLockBrake					: BOOL;
	s_bExecuteBrakeRelease				: BOOL;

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
	
                                     
// Alarms
	s_fbAlmServoDrive					: FB_AlarmHandler;									// Error message from servo drive. Errorcode in s_stHmi. nErrorCode 
	s_fbAlmRefToLong					: FB_AlarmHandler;									// The traveling distance is too long at a reference run 
	s_fbAlmPower						: FB_AlarmHandler;									// The drive has no power
// Warnings                             
	s_fbAlmRefRunning					: FB_AlarmHandler;									// Reference run is active 
	s_fbAlmNotRef						: FB_AlarmHandler;									// The drive must be referenced 
	                          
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
| `s_iMaster1` | `ITF_CM_Encoder` | `` | Interfaces to master axis |
| `s_iMaster2` | `ITF_CM_Encoder` | `` |  |
| `s_iMaster3` | `ITF_CM_Encoder` | `` |  |
| `s_iMaster4` | `ITF_CM_Encoder` | `` |  |
| `s_DtReference` | `FB_DigitalInput` | `` | Reference switch |
| `s_bForceLockBrake` | `BOOL` | `` | Brake control |
| `s_bForceUnLockBrake` | `BOOL` | `` |  |
| `s_bExecuteBrakeRelease` | `BOOL` | `` |  |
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
| `s_fbAlmServoDrive` | `FB_AlarmHandler` | `` | Error message from servo drive. Errorcode in s_stHmi. nErrorCode |
| `s_fbAlmRefToLong` | `FB_AlarmHandler` | `` | The traveling distance is too long at a reference run |
| `s_fbAlmPower` | `FB_AlarmHandler` | `` | The drive has no power |
| `s_fbAlmRefRunning` | `FB_AlarmHandler` | `` | Reference run is active |
| `s_fbAlmNotRef` | `FB_AlarmHandler` | `` | The drive must be referenced |
| `s_bIgnoreAtPos` | `BOOL` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Alarms` | `` |
| `_m_BrakeControl` | `` |
| `_m_CallMCFunctions` | `` |
| `_m_CallMCPower` | `` |
| `_m_Init` | `` |
| `_m_Inputs` | `` |
| `_m_Reset` | `` |
| `m_BrakeLock` | `` |
| `m_BrakeUnLock` | `` |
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
| `p_bStaBrakeUnlocked` | `` |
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
| `p_itfStaReferenceSensor` | `` |
| `p_nModuloSetTurns` | `` |
