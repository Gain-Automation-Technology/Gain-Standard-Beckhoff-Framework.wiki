[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# CM_Servo_Base (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/CM_Servo_Base.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/CM_Servo_Base.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_bEmrStopOk` | Input | `BOOL` | | Emergency stop OK |
| `i_fOverride` | Input | `LREAL` | | Override % for movement |
| `i_bDisableForward` | Input | `BOOL` | | Forward disabled |
| `i_bDisableReverse` | Input | `BOOL` | | Reverse disabled |
| `i_bDisableAxis` | Input | `BOOL` | | Used for external disableling of axis |
| `m_EmrStop` | Method | `` | | Emergency Stop, stop the axis.
Uses the Beckhoff library function MC_Stop
Returns TRUE if axis is stopped. |
| `m_FastTask` | Method | `` | | Call all the fast task function blocks inside this method.
Returns TRUE when METHOD is called |
| `m_GearIn` | Method | `` | | Activates a linear master-slave coupling (gear coupling). The gear ratio is fixed. 
Uses the Beckhoff library function MC_GearIn 
Returns TRUE if coupling was succesful |
| `m_GearInDyn` | Method | `` | | Activates a linear master-slave coupling (gear coupling). The gear ratio can be adjusted dynamically.
Uses the Beckhoff library function MC_GearInDyn 
Returns TRUE if coupling was succesful |
| `m_GearInDynGearRatio` | Method | `` | | Set new gear ratio. 
Uses the Beckhoff library function MC_GearInDyn 
Returns TRUE if gear ratio was set successfully |
| `m_GearInMultiMaster` | Method | `` | | Activates a linear master-slave coupling (gear coupling) for up to four different master axes. The gear ratio can be adjusted dynamically. 
Uses the Beckhoff library function MC_GearInMultiMaster 
Returns TRUE if coupling was succesful |
| `m_GearOut` | Method | `` | | Deactivates a master-slave coupling. 
Uses the Beckhoff library function MC_GearOut 
Returns TRUE if axis was successfully uncoupled. |
| `m_Halt` | Method | `` | | Stops an axis with a defined braking ramp. 
Uses the Beckhoff library function MC_Halt 
Returns TRUE if axis is stopped. |
| `m_Home` | Method | `` | | Move/Home to the reference position. 
Uses the Beckhoff library function MC_Home.
Do a reference run by using the Beckhoff library function MC_Home.

Returns TRUE if servo is referenced AND ready to move. |
| `m_Jog` | Method | `` | | The command is executed with rising edge, and the axis is moved in positive direction of travel. 
Depending on the operation mode (see mode), the axis moves as long as the signal remains TRUE, 
or it stops automatically after a specified distance. During the motion no further signal edges are accepted 
(this includes the JogBackwards input). If signal edges occur simultaneously at the JogForward and JogBackwards inputs, 
JogForward has priority. |
| `m_Main` | Method | `` | | Main method of the Control Module |
| `m_MoveAbsolute` | Method | `` | | Start absolute movement. Give acceleration, deceleration, jerk, speed and position as input.
Uses the Beckhoff library function MC_MoveAbsolute  
Returns TRUE when movement is started |
| `m_MoveRelative` | Method | `` | | Start relative movement. Give acceleration, deceleration, jerk, speed and position as input.
Uses the Beckhoff library function MC_MoveRelative   
Returns TRUE when movement is started |
| `m_MoveSuperImposed` | Method | `` | | Starts a relative superimposed movement while the axis is already moving. 
Uses the Beckhoff library function MC_MoveSuperImposed 
Returns TRUE if superimposed movement was succesfully completed. |
| `m_MoveVelocity` | Method | `` | | Start forwards movement. Give acceleration, deceleration, jerk, and speed as input.
Uses the Beckhoff library function MC_MoveVelocity  
Returns TRUE when the action is started. |
| `m_PowerOff` | Method | `` | | Power off Axis. 
Uses the Beckhoff library function MC_Power
Returns TRUE if servo is disabled/not ready to move. |
| `m_PowerOn` | Method | `` | | Power on Axis. 
Uses the Beckhoff library function MC_Power
Returns TRUE if servo is enabled/ready to move |
| `m_Stop` | Method | `` | | Stops an axis with a defined braking ramp and locks it against other motion commands.
Uses the Beckhoff library function MC_Stop   
Returns TRUE if axis has stopped. |
| `m_UpdateAxisState` | Method | `` | | Update the axis state. |
| `p_anActiveCamTables` | Property | `ARRAY [0..7] OF UINT` | | // Active cam tables |
| `p_astCamtableState` | Property | `ARRAY[0..7] OF NCTOPLC_AXIS_REF_CAMCOUPLINGSTATE` | | Couple state of each active cam table |
| `p_bStaAxisPowerOn` | Property | `BOOL` | | Get the status of the Axis. TRUE = enabled, FALSE = disabled. |
| `p_bStaInPos` | Property | `BOOL` | | Get the status of the position of the axis. TRUE = in position, FALSE = not in position. |
| `p_bStaInPositionTolerance` | Property | `BOOL` | | Get the status of the position of the axis with tolerance. TRUE = in position, FALSE = not in position. |
| `p_bStaInSynchronizedMotion` | Property | `BOOL` | | Get the status of servo is synchronised and moves synchronously |
| `p_bStaReady` | Property | `BOOL` | | Get status servo is ready to move |
| [p_eStaCoupleState](E_CM_Servo_CoupleState-(DUT)-GSBF_Common) | Property | `E_CM_Servo_CoupleState` | | Get couple state |
| `p_fStaActTorque` | Property | `LREAL` | | Get fActualTorque |
| `p_fStaModuloSetPos` | Property | `LREAL` | | Get the commanded position modulo |
| `p_fStaPosDiff` | Property | `LREAL` | | Get actual lag distance |
| `p_fStaReqPosition` | Property | `LREAL` | | Requested position at the start of a command |
| `p_fStaSetAcc` | Property | `LREAL` | | Get commanded Acceleration |
| `p_fStaSetJerk` | Property | `LREAL` | | Get commanded position |
| `p_fStaSetPos` | Property | `LREAL` | | Get commanded position |
| `p_fStaSetVelo` | Property | `LREAL` | | Get the commanded speed |
| `p_nModuloSetTurns` | Property | `DINT` | | Get commanded turns modulo |
| `m_AddAddOn` | Method | `ITF_CM_ServoAddOn` | CM_Encoder_Base | Add AddOn (I_CM_ServoAddOn) |
| `m_CalculateBiasOffset` | Method | `LREAL` | CM_Encoder_Base | Calibrate the axis 
Returns TRUE when calculation is ready. |
| `m_NCReadParam` | Method | `BOOL` | CM_Encoder_Base | Reads the parameter indicated by the parameter number.
Uses the Beckhoff library function MC_ReadParameter
Returns TRUE when parameter is read. |
| `m_NCWriteBoolParam` | Method | `BOOL` | CM_Encoder_Base | Writes the value given as input to the BOOL-parameter indicated by the parameter number.
Uses the Beckhoff library function MC_WriteBoolParameter
Returns TRUE when BOOL parameter is written. |
| `m_NCWriteParam` | Method | `BOOL` | CM_Encoder_Base | Writes the value given as input to the parameter indicated by the parameter number.
Uses the Beckhoff library function MC_WriteParameter
Returns TRUE when parameter is written. |
| `m_ResetCalibration` | Method | `BOOL` | CM_Encoder_Base | Reset the reference without performing any motion or changing the position.
Uses the Beckhoff library function MC_Home
Returns TRUE when calibration/reference is reset. |
| `m_SetHomed` | Method | `BOOL` | CM_Encoder_Base | Set the reference without performing any motion or changing position.
Uses the Beckhoff library function MC_Home
 Returns TRUE if reference is set. |
| `m_SetPosition` | Method | `BOOL` | CM_Encoder_Base | Set the actual Position with i_fPosition.
Uses the Beckhoff library function MC_SetPosition
Returns TRUE if actual position is set with i_fPosition |
| `m_setServoCommandError` | Method | `` | CM_Encoder_Base | Set servo command error |
| `m_WritePositionBias` | Method | `BOOL` | CM_Encoder_Base | Write position bias. 
Uses the Beckhoff library function MC_Home.
Write the bias ('AxisEncoderOffset') from 'i_stConfig.fSetReferencePos)' to the axis.

Returns TRUE if servo is referenced AND ready to move. |
| `m_AddHmi` | Method | `ITF_Hmi_Base` | FB_CM_Base | Method to add HMI.
Returns TRUE if HMI is added. |
| `p_bStaHomed` | Property | `BOOL` | CM_Encoder_Base | Get the status of the axis reference. TRUE = Axis is referenced, FALSE = Axis is not referenced. |
| `p_fStaActAcc` | Property | `LREAL` | CM_Encoder_Base | Get actual acceleration |
| `p_fStaActPos` | Property | `LREAL` | CM_Encoder_Base | Get actual position |
| `p_fStaActSpeed` | Property | `LREAL` | CM_Encoder_Base | Get actual velocity |
| `p_fStaModuloActPos` | Property | `LREAL` | CM_Encoder_Base | Get actual position modulo |
| `p_nStaModuloActTurns` | Property | `DINT` | CM_Encoder_Base | Get turns modulo |
| `p_nStaNCErrorCode` | Property | `UDINT` | CM_Encoder_Base | Get s_nNCError |
| `p_pIQAxis` | Property | `POINTER TO AXIS_REF` | CM_Encoder_Base |  |
| `p_rstAxisParameterSet` | Property | `REFERENCE TO ST_AxisParameterSet` | CM_Encoder_Base | Get reference of s_stParameterSet |
| `p_rstAxisRef` | Property | `REFERENCE TO AXIS_REF` | CM_Encoder_Base | Get reference of IQ_Axis |
| `p_rstAxisStatus` | Property | `REFERENCE TO ST_AxisStatus` | CM_Encoder_Base | Get reference of IQ_Axis.Status |
| `p_stNcToPlc` | Property | `NCTOPLC_AXIS_REF` | CM_Encoder_Base | Get values of NCTOPLC |
| `p_bAlwManualCtrl` | Property | `bool` | FB_CM_Base | Get 'Allow Manual Control'  status |
| `p_bStaEnable` | Property | `BOOL` | FB_CM_Base | Get 'Enabled'  status |
| `p_eAlarmState` | Property | `E_Alarm_Severity` | FB_CM_Base | Highest active alarm state |
| `p_itfAlarmCollector` | Property | `ITF_AlarmCollector` | FB_CM_Base | Status of the Alarm Collector |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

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

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfMaster1` | [ITF_CM_Encoder_Base](ITF_CM_Encoder_Base-%28ITF%29-GSBF_Common) | `` | Interfaces to master axis |
| `s_itfMaster2` | [ITF_CM_Encoder_Base](ITF_CM_Encoder_Base-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfMaster3` | [ITF_CM_Encoder_Base](ITF_CM_Encoder_Base-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfMaster4` | [ITF_CM_Encoder_Base](ITF_CM_Encoder_Base-%28ITF%29-GSBF_Common) | `` |  |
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
| `s_itfConfigServo_Base` | [ITF_CM_Servo_Base_Config](ITF_CM_Servo_Base_Config-%28ITF%29-GSBF_Common) | `s_fbConfigServo_Base` | Configuration struct as an interface |
| `s_fbConfigServo_Base` | [FB_CM_Servo_Base_Config](FB_CM_Servo_Base_Config-%28POU%29-GSBF_Common) | `` |  |
| `s_itfStatisticsServo_Base` | [ITF_CM_Base_Statistics](ITF_CM_Base_Statistics-%28ITF%29-GSBF_Common) | `s_fbStatisticsServo_Base` | Statistics |
| `s_fbStatisticsServo_Base` | [FB_CM_Base_Statistics](FB_CM_Base_Statistics-%28POU%29-GSBF_Common) | `` |  |
| `s_itfAlarmsServo_Base` | [ITF_CM_Servo_Base_Alarms](ITF_CM_Servo_Base_Alarms-%28ITF%29-GSBF_Common) | `s_fbAlarmsServo_Base` |  |
| `s_fbAlarmsServo_Base` | [FB_CM_Servo_Base_Alarms](FB_CM_Servo_Base_Alarms-%28POU%29-GSBF_Common) | `` |  |
| `s_bIgnoreAtPos` | `BOOL` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Alarms` | `` |
| `_m_CallMCFunctions` | `` |
| `_m_CallMCPower` | `` |
| `_m_Init` | `` |
| `_m_InitInterfaces` | `BOOL` |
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
| `p_anActiveCamTables` | `ARRAY [0..7] OF UINT` |
| `p_astCamtableState` | `ARRAY[0..7] OF NCTOPLC_AXIS_REF_CAMCOUPLINGSTATE` |
| `p_bStaAxisPowerOn` | `BOOL` |
| `p_bStaInPos` | `BOOL` |
| `p_bStaInPositionTolerance` | `BOOL` |
| `p_bStaInSynchronizedMotion` | `BOOL` |
| `p_bStaReady` | `BOOL` |
| `p_eStaCoupleState` | `E_CM_Servo_CoupleState` |
| `p_fStaActTorque` | `LREAL` |
| `p_fStaModuloSetPos` | `LREAL` |
| `p_fStaPosDiff` | `LREAL` |
| `p_fStaReqPosition` | `LREAL` |
| `p_fStaSetAcc` | `LREAL` |
| `p_fStaSetJerk` | `LREAL` |
| `p_fStaSetPos` | `LREAL` |
| `p_fStaSetVelo` | `LREAL` |
| `p_nModuloSetTurns` | `DINT` |
