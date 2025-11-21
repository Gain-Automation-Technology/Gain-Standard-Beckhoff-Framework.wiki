[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# CM_ServoAX8000 (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoAX8000/CM_ServoAX8000.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoAX8000/CM_ServoAX8000.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_bExtReferenceSignal` | Input | `BOOL` | | External reference signal for custom reference methodes |
| `m_BrakeLock` | Method | `` | | Locks the brake of the servo. |
| `m_BrakeUnLock` | Method | `` | | Unlocks the brake of the servo. |
| `m_Home` | Method | `` | | Move/Home to the reference position. 
Uses the Beckhoff library function MC_Home.
Do a reference run by using the Beckhoff library function MC_Home.

Returns TRUE if servo is referenced AND ready to move. |
| `m_Main` | Method | `` | | Main method of the Control Module |
| `p_bStaBrakeUnlocked` | Property | `BOOL` | | Get the status of the brake. TRUE = unlocked, FALSE = locked. |
| `p_fStaActTorque` | Property | `LREAL` | | Get fActualTorque |
| `p_itfAlarms` | Property | `ITF_CM_ServoAX8000_Alarms` | | Gets the interface to the alarms |
| `p_itfConfig` | Property | `ITF_CM_ServoAX8000_Config` | | Gets the interface to the configuration |
| `p_itfHardware` | Property | `ITF_CM_ServoAX8000_Hardware` | | Gets the interface to the hardware |
| `p_itfStaReferenceSensor` | Property | `ITF_DigitalInput` | | Get the interface of the reference sensor. |
| `p_itfStatistics` | Property | `ITF_CM_Base_Statistics` | | Gets the interface to the Statistics |
| `p_nStaDriveErrorCode` | Property | `UDINT` | | Get s_nDriveError |
| `m_EmrStop` | Method | `BOOL` | CM_Servo_Base | Emergency Stop, stop the axis.
Uses the Beckhoff library function MC_Stop
Returns TRUE if axis is stopped. |
| `m_FastTask` | Method | `BOOL` | CM_Servo_Base | Call all the fast task function blocks inside this method.
Returns TRUE when METHOD is called |
| `m_GearIn` | Method | `BOOL` | CM_Servo_Base | Activates a linear master-slave coupling (gear coupling). The gear ratio is fixed. 
Uses the Beckhoff library function MC_GearIn 
Returns TRUE if coupling was succesful |
| `m_GearInDyn` | Method | `BOOL` | CM_Servo_Base | Activates a linear master-slave coupling (gear coupling). The gear ratio can be adjusted dynamically.
Uses the Beckhoff library function MC_GearInDyn 
Returns TRUE if coupling was succesful |
| `m_GearInDynGearRatio` | Method | `LREAL` | CM_Servo_Base | Set new gear ratio. 
Uses the Beckhoff library function MC_GearInDyn 
Returns TRUE if gear ratio was set successfully |
| `m_GearInMultiMaster` | Method | `BOOL` | CM_Servo_Base | Activates a linear master-slave coupling (gear coupling) for up to four different master axes. The gear ratio can be adjusted dynamically. 
Uses the Beckhoff library function MC_GearInMultiMaster 
Returns TRUE if coupling was succesful |
| `m_GearOut` | Method | `BOOL` | CM_Servo_Base | Deactivates a master-slave coupling. 
Uses the Beckhoff library function MC_GearOut 
Returns TRUE if axis was successfully uncoupled. |
| `m_Halt` | Method | `BOOL` | CM_Servo_Base | Stops an axis with a defined braking ramp. 
Uses the Beckhoff library function MC_Halt 
Returns TRUE if axis is stopped. |
| `m_Jog` | Method | `BOOL` | CM_Servo_Base | The command is executed with rising edge, and the axis is moved in positive direction of travel. 
Depending on the operation mode (see mode), the axis moves as long as the signal remains TRUE, 
or it stops automatically after a specified distance. During the motion no further signal edges are accepted 
(this includes the JogBackwards input). If signal edges occur simultaneously at the JogForward and JogBackwards inputs, 
JogForward has priority. |
| `m_MoveAbsolute` | Method | `BOOL` | CM_Servo_Base | Start absolute movement. Give acceleration, deceleration, jerk, speed and position as input.
Uses the Beckhoff library function MC_MoveAbsolute  
Returns TRUE when movement is started |
| `m_MoveRelative` | Method | `BOOL` | CM_Servo_Base | Start relative movement. Give acceleration, deceleration, jerk, speed and position as input.
Uses the Beckhoff library function MC_MoveRelative   
Returns TRUE when movement is started |
| `m_MoveSuperImposed` | Method | `BOOL` | CM_Servo_Base | Starts a relative superimposed movement while the axis is already moving. 
Uses the Beckhoff library function MC_MoveSuperImposed 
Returns TRUE if superimposed movement was succesfully completed. |
| `m_MoveVelocity` | Method | `BOOL` | CM_Servo_Base | Start forwards movement. Give acceleration, deceleration, jerk, and speed as input.
Uses the Beckhoff library function MC_MoveVelocity  
Returns TRUE when the action is started. |
| `m_PowerOff` | Method | `` | CM_Servo_Base | Power off Axis. 
Uses the Beckhoff library function MC_Power
Returns TRUE if servo is disabled/not ready to move. |
| `m_PowerOn` | Method | `` | CM_Servo_Base | Power on Axis. 
Uses the Beckhoff library function MC_Power
Returns TRUE if servo is enabled/ready to move |
| `m_Stop` | Method | `BOOL` | CM_Servo_Base | Stops an axis with a defined braking ramp and locks it against other motion commands.
Uses the Beckhoff library function MC_Stop   
Returns TRUE if axis has stopped. |
| `m_UpdateAxisState` | Method | `TON` | CM_Servo_Base | Update the axis state. |
| `m_AddAddOn` | Method | `ITF_CM_ServoAddOn` | CM_Encoder_Base | Add AddOn (I_CM_ServoAddOn) |
| `m_CalculateBiasOffset` | Method | `LREAL` | CM_Encoder_Base | Calibrate the axis 
Returns TRUE when calculation is ready. |
| `m_FastTask` | Method | `BOOL` | CM_Encoder_Base | Call all the fast task function blocks inside this method. 
Returns TRUE when method is called |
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
| `m_UpdateAxisState` | Method | `` | CM_Encoder_Base | Update the axis state. |
| `m_WritePositionBias` | Method | `BOOL` | CM_Encoder_Base | Write position bias. 
Uses the Beckhoff library function MC_Home.
Write the bias ('AxisEncoderOffset') from 'i_stConfig.fSetReferencePos)' to the axis.

Returns TRUE if servo is referenced AND ready to move. |
| `m_AddHmi` | Method | `ITF_Hmi_Base` | FB_CM_Base | Method to add HMI.
Returns TRUE if HMI is added. |
| `p_anActiveCamTables` | Property | `ARRAY [0..7] OF UINT` | CM_Servo_Base | // Active cam tables |
| `p_astCamtableState` | Property | `ARRAY[0..7] OF NCTOPLC_AXIS_REF_CAMCOUPLINGSTATE` | CM_Servo_Base | Couple state of each active cam table |
| `p_bStaAxisPowerOn` | Property | `BOOL` | CM_Servo_Base | Get the status of the Axis. TRUE = enabled, FALSE = disabled. |
| `p_bStaInPos` | Property | `BOOL` | CM_Servo_Base | Get the status of the position of the axis. TRUE = in position, FALSE = not in position. |
| `p_bStaInPositionTolerance` | Property | `BOOL` | CM_Servo_Base | Get the status of the position of the axis with tolerance. TRUE = in position, FALSE = not in position. |
| `p_bStaInSynchronizedMotion` | Property | `BOOL` | CM_Servo_Base | Get the status of servo is synchronised and moves synchronously |
| `p_bStaReady` | Property | `BOOL` | CM_Servo_Base | Get status servo is ready to move |
| `p_eStaCoupleState` | Property | `E_CM_Servo_CoupleState` | CM_Servo_Base | Get couple state |
| `p_fStaModuloSetPos` | Property | `LREAL` | CM_Servo_Base | Get the commanded position modulo |
| `p_fStaPosDiff` | Property | `LREAL` | CM_Servo_Base | Get actual lag distance |
| `p_fStaReqPosition` | Property | `LREAL` | CM_Servo_Base | Requested position at the start of a command |
| `p_fStaSetAcc` | Property | `LREAL` | CM_Servo_Base | Get commanded Acceleration |
| `p_fStaSetJerk` | Property | `LREAL` | CM_Servo_Base | Get commanded position |
| `p_fStaSetPos` | Property | `LREAL` | CM_Servo_Base | Get commanded position |
| `p_fStaSetVelo` | Property | `LREAL` | CM_Servo_Base | Get the commanded speed |
| `p_nModuloSetTurns` | Property | `DINT` | CM_Servo_Base | Get commanded turns modulo |
| `p_anActiveCamTables` | Property | `ARRAY [0..7] OF UINT` | CM_Encoder_Base | // Active cam tables |
| `p_astCamtableState` | Property | `ARRAY[0..7] OF NCTOPLC_AXIS_REF_CAMCOUPLINGSTATE` | CM_Encoder_Base | Couple state of each active cam table |
| `p_bStaHomed` | Property | `BOOL` | CM_Encoder_Base | Get the status of the axis reference. TRUE = Axis is referenced, FALSE = Axis is not referenced. |
| `p_bStaReady` | Property | `BOOL` | CM_Encoder_Base | Get status servo is ready to move |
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

CM_ServoAX5000 is used to control AX8000 series Servo Drives.
This control module extends the CM_Servo_Base and therefore inherits the properties and functionalities of CM_Servo_Base.

## Declaration

```st
(* CM_ServoAX5000 is used to control AX8000 series Servo Drives.
This control module extends the CM_Servo_Base and therefore inherits the properties and functionalities of CM_Servo_Base.
*)
FUNCTION_BLOCK CM_ServoAX8000 EXTENDS CM_Servo_Base IMPLEMENTS ITF_CM_ServoAX8000
VAR_INPUT
	i_bExtReferenceSignal				: BOOL;												// External reference signal for custom reference methodes
END_VAR
VAR
// Config
	s_itfConfig							: ITF_CM_ServoAX8000_Config := s_fbConfig;	// Configuration struct as an interface
	{attribute 'hide'}
	s_fbConfig							: FB_CM_ServoAX8000_Config;

// Statistics
	s_itfStatistics						: ITF_CM_Base_Statistics := s_fbStatistics;
	{attribute 'hide'}
	s_fbStatistics						: FB_CM_Base_Statistics;

// Alarms
	s_itfAlarms							: ITF_CM_ServoAX8000_Alarms := s_fbAlarms;
	{attribute 'hide'}
	s_fbAlarms							: FB_CM_ServoAX8000_Alarms;

	s_fbHardware						: FB_CM_ServoAX8000_Hardware;

	//Brake control
	s_bForceLockBrake					: BOOL;
	s_bForceUnLockBrake					: BOOL;
	s_bExecuteBrakeRelease				: BOOL;

//	I_DriveDiagCode				AT %I*	:	UDINT;												(* Diagnostic Code *)
//	Q_MrTorque					AT %Q*	:	INT;												(* Requested Torque limit 1000 = 100% *)
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bExtReferenceSignal` | `BOOL` | `` | External reference signal for custom reference methodes |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` | [ITF_CM_ServoAX8000_Config](ITF_CM_ServoAX8000_Config-%28ITF%29-GSBF_Common) | `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` | [FB_CM_ServoAX8000_Config](FB_CM_ServoAX8000_Config-%28POU%29-GSBF_Common) | `` |  |
| `s_itfStatistics` | [ITF_CM_Base_Statistics](ITF_CM_Base_Statistics-%28ITF%29-GSBF_Common) | `s_fbStatistics` | Statistics |
| `s_fbStatistics` | [FB_CM_Base_Statistics](FB_CM_Base_Statistics-%28POU%29-GSBF_Common) | `` |  |
| `s_itfAlarms` | [ITF_CM_ServoAX8000_Alarms](ITF_CM_ServoAX8000_Alarms-%28ITF%29-GSBF_Common) | `s_fbAlarms` |  |
| `s_fbAlarms` | [FB_CM_ServoAX8000_Alarms](FB_CM_ServoAX8000_Alarms-%28POU%29-GSBF_Common) | `` |  |
| `s_fbHardware` | [FB_CM_ServoAX8000_Hardware](FB_CM_ServoAX8000_Hardware-%28POU%29-GSBF_Common) | `` |  |
| `s_bForceLockBrake` | `BOOL` | `` | Brake control |
| `s_bForceUnLockBrake` | `BOOL` | `` |  |
| `s_bExecuteBrakeRelease` | `BOOL` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Alarms` | `` |
| `_m_BrakeControl` | `` |
| `_m_Init` | `` |
| `_m_InitInterfaces` | `BOOL` |
| `_m_Inputs` | `` |
| `m_BrakeLock` | `` |
| `m_BrakeUnLock` | `` |
| `m_Home` | `` |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaBrakeUnlocked` | `BOOL` |
| `p_fStaActTorque` | `LREAL` |
| `p_itfAlarms` | `ITF_CM_ServoAX8000_Alarms` |
| `p_itfConfig` | `ITF_CM_ServoAX8000_Config` |
| `p_itfHardware` | `ITF_CM_ServoAX8000_Hardware` |
| `p_itfStaReferenceSensor` | `ITF_DigitalInput` |
| `p_itfStatistics` | `ITF_CM_Base_Statistics` |
| `p_nStaDriveErrorCode` | `UDINT` |
