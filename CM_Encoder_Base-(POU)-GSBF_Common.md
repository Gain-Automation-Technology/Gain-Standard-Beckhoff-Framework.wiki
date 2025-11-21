[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# CM_Encoder_Base (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `m_AddAddOn` | Method | `` | | Add AddOn (I_CM_ServoAddOn) |
| `m_CalculateBiasOffset` | Method | `` | | Calibrate the axis 
Returns TRUE when calculation is ready. |
| `m_FastTask` | Method | `` | | Call all the fast task function blocks inside this method. 
Returns TRUE when method is called |
| `m_Main` | Method | `` | | Main method of the Control Module |
| `m_NCReadParam` | Method | `` | | Reads the parameter indicated by the parameter number.
Uses the Beckhoff library function MC_ReadParameter
Returns TRUE when parameter is read. |
| `m_NCWriteBoolParam` | Method | `` | | Writes the value given as input to the BOOL-parameter indicated by the parameter number.
Uses the Beckhoff library function MC_WriteBoolParameter
Returns TRUE when BOOL parameter is written. |
| `m_NCWriteParam` | Method | `` | | Writes the value given as input to the parameter indicated by the parameter number.
Uses the Beckhoff library function MC_WriteParameter
Returns TRUE when parameter is written. |
| `m_ResetCalibration` | Method | `` | | Reset the reference without performing any motion or changing the position.
Uses the Beckhoff library function MC_Home
Returns TRUE when calibration/reference is reset. |
| `m_SetHomed` | Method | `` | | Set the reference without performing any motion or changing position.
Uses the Beckhoff library function MC_Home
 Returns TRUE if reference is set. |
| `m_SetPosition` | Method | `` | | Set the actual Position with i_fPosition.
Uses the Beckhoff library function MC_SetPosition
Returns TRUE if actual position is set with i_fPosition |
| `m_setServoCommandError` | Method | `` | | Set servo command error |
| `m_UpdateAxisState` | Method | `` | | Update the axis state. |
| `m_WritePositionBias` | Method | `` | | Write position bias. 
Uses the Beckhoff library function MC_Home.
Write the bias ('AxisEncoderOffset') from 'i_stConfig.fSetReferencePos)' to the axis.

Returns TRUE if servo is referenced AND ready to move. |
| `p_anActiveCamTables` | Property | `ARRAY [0..7] OF UINT` | | // Active cam tables |
| `p_astCamtableState` | Property | `ARRAY[0..7] OF NCTOPLC_AXIS_REF_CAMCOUPLINGSTATE` | | Couple state of each active cam table |
| `p_bStaHomed` | Property | `BOOL` | | Get the status of the axis reference. TRUE = Axis is referenced, FALSE = Axis is not referenced. |
| `p_bStaReady` | Property | `BOOL` | | Get status servo is ready to move |
| `p_fStaActAcc` | Property | `LREAL` | | Get actual acceleration |
| `p_fStaActPos` | Property | `LREAL` | | Get actual position |
| `p_fStaActSpeed` | Property | `LREAL` | | Get actual velocity |
| `p_fStaActTorque` | Property | `LREAL` | | Get fActualTorque |
| `p_fStaModuloActPos` | Property | `LREAL` | | Get actual position modulo |
| `p_nStaModuloActTurns` | Property | `DINT` | | Get turns modulo |
| `p_nStaNCErrorCode` | Property | `UDINT` | | Get s_nNCError |
| `p_pIQAxis` | Property | `POINTER TO AXIS_REF` | |  |
| `p_rstAxisParameterSet` | Property | `REFERENCE TO ST_AxisParameterSet` | | Get reference of s_stParameterSet |
| `p_rstAxisRef` | Property | `REFERENCE TO AXIS_REF` | | Get reference of IQ_Axis |
| `p_rstAxisStatus` | Property | `REFERENCE TO ST_AxisStatus` | | Get reference of IQ_Axis.Status |
| `p_stNcToPlc` | Property | `NCTOPLC_AXIS_REF` | | Get values of NCTOPLC |
| `m_AddHmi` | Method | `ITF_Hmi_Base` | FB_CM_Base | Method to add HMI.
Returns TRUE if HMI is added. |
| `p_bAlwManualCtrl` | Property | `bool` | FB_CM_Base | Get 'Allow Manual Control'  status |
| `p_bStaEnable` | Property | `BOOL` | FB_CM_Base | Get 'Enabled'  status |
| `p_eAlarmState` | Property | `E_Alarm_Severity` | FB_CM_Base | Highest active alarm state |
| `p_itfAlarmCollector` | Property | `ITF_AlarmCollector` | FB_CM_Base | Status of the Alarm Collector |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Description

This control module can be used for encoders.
 The control module takes i_stConfig (REFERENCE TO ST_CM_Servo_Config) as input.
Here the configuration of the encoder can be set (Reference, alarms, axis type, whether the motor has a broke or not, etc)
As output it gives the status of the servo (ready or not ready), the actual position, actual speed, actual acceleration, etc.
This control module also gives the possibility to Read/Write certain parameters, to set or reset the reference, to calibrate the axis, etc.

## Declaration

```st
(* This control module can be used for encoders.
 The control module takes i_stConfig (REFERENCE TO ST_CM_Servo_Config) as input.
Here the configuration of the encoder can be set (Reference, alarms, axis type, whether the motor has a broke or not, etc)
As output it gives the status of the servo (ready or not ready), the actual position, actual speed, actual acceleration, etc.
This control module also gives the possibility to Read/Write certain parameters, to set or reset the reference, to calibrate the axis, etc.
*)
FUNCTION_BLOCK ABSTRACT CM_Encoder_Base EXTENDS FB_CM_Base IMPLEMENTS ITF_CM_Encoder_Base
VAR
	//Axis data
	IQ_Axis								: AXIS_REF;
	s_stParameterSet					: ST_AxisParameterSet;

	s_bHomed							: BOOL;												//Axis homed 
	s_fSetReferencePosPrev				: LREAL;											//Previous reference position
	s_nNCError							: UDINT;											//Actual error of NC
	
	//Addons
	s_aitfAddOn							: ARRAY[1..10] OF ITF_CM_ServoAddOn;				//Coupled addons
	s_nNrOffAddons						: INT;
	
	// Config
	s_itfConfigEncoder_Base				: ITF_CM_Encoder_Base_Config := s_fbConfigEncoder_Base;	// Configuration struct as an interface
	{attribute 'hide'}
	s_fbConfigEncoder_Base				: FB_CM_Encoder_Base_Config;
	// Statistics
	s_itfStatisticsEncoder_Base			: ITF_CM_Base_Statistics := s_fbStatisticsEncoder_Base;
	{attribute 'hide'}
	s_fbStatisticsEncoder_Base			: FB_CM_Base_Statistics;

// Alarms
	s_itfAlarmsEncoder_Base			: ITF_CM_Encoder_Base_Alarms := s_fbAlarmsEncoder_Base;
	{attribute 'hide'}
	s_fbAlarmsEncoder_Base			: FB_CM_Encoder_Base_Alarms;

	//MC functions
	s_fbReset							: MC_Reset;
	s_fbSetPosition						: MC_SetPosition;
	s_fbHome							: MC_Home;
	s_fbReadParam						: MC_ReadParameter;
	s_fbReadParamSet					: MC_ReadParameterSet;
	s_fbWriteParam						: MC_WriteParameter;
	s_fbWriteBoolParam					: MC_WriteBoolParameter;
	s_stAxisParam						: ST_AxisParameterSet;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `IQ_Axis` | `AXIS_REF` | `` | Axis data |
| `s_stParameterSet` | `ST_AxisParameterSet` | `` |  |
| `s_bHomed` | `BOOL` | `` | Axis homed |
| `s_fSetReferencePosPrev` | `LREAL` | `` | Previous reference position |
| `s_nNCError` | `UDINT` | `` | Actual error of NC |
| `s_aitfAddOn` | [ARRAY[1..10] OF ITF_CM_ServoAddOn](ITF_CM_ServoAddOn-%28ITF%29-GSBF_Common) | `` | Coupled addons |
| `s_nNrOffAddons` | `INT` | `` |  |
| `s_itfConfigEncoder_Base` | [ITF_CM_Encoder_Base_Config](ITF_CM_Encoder_Base_Config-%28ITF%29-GSBF_Common) | `s_fbConfigEncoder_Base` | Configuration struct as an interface |
| `s_fbConfigEncoder_Base` | [FB_CM_Encoder_Base_Config](FB_CM_Encoder_Base_Config-%28POU%29-GSBF_Common) | `` |  |
| `s_itfStatisticsEncoder_Base` | [ITF_CM_Base_Statistics](ITF_CM_Base_Statistics-%28ITF%29-GSBF_Common) | `s_fbStatisticsEncoder_Base` | Statistics |
| `s_fbStatisticsEncoder_Base` | [FB_CM_Base_Statistics](FB_CM_Base_Statistics-%28POU%29-GSBF_Common) | `` |  |
| `s_itfAlarmsEncoder_Base` | [ITF_CM_Encoder_Base_Alarms](ITF_CM_Encoder_Base_Alarms-%28ITF%29-GSBF_Common) | `s_fbAlarmsEncoder_Base` |  |
| `s_fbAlarmsEncoder_Base` | [FB_CM_Encoder_Base_Alarms](FB_CM_Encoder_Base_Alarms-%28POU%29-GSBF_Common) | `` |  |
| `s_fbReset` | `MC_Reset` | `` |  |
| `s_fbSetPosition` | `MC_SetPosition` | `` |  |
| `s_fbHome` | `MC_Home` | `` |  |
| `s_fbReadParam` | `MC_ReadParameter` | `` |  |
| `s_fbReadParamSet` | `MC_ReadParameterSet` | `` |  |
| `s_fbWriteParam` | `MC_WriteParameter` | `` |  |
| `s_fbWriteBoolParam` | `MC_WriteBoolParameter` | `` |  |
| `s_stAxisParam` | `ST_AxisParameterSet` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Alarms` | `` |
| `_m_CallMCFunctions` | `` |
| `_m_Init` | `` |
| `_m_InitInterfaces` | `BOOL` |
| `_m_ReadAllParameters` | `` |
| `_m_Reset` | `` |
| `m_AddAddOn` | `` |
| `m_CalculateBiasOffset` | `` |
| `m_FastTask` | `` |
| `m_Main` | `` |
| `m_NCReadParam` | `` |
| `m_NCWriteBoolParam` | `` |
| `m_NCWriteParam` | `` |
| `m_ResetCalibration` | `` |
| `m_SetHomed` | `` |
| `m_SetPosition` | `` |
| `m_setServoCommandError` | `` |
| `m_UpdateAxisState` | `` |
| `m_WritePositionBias` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_anActiveCamTables` | `ARRAY [0..7] OF UINT` |
| `p_astCamtableState` | `ARRAY[0..7] OF NCTOPLC_AXIS_REF_CAMCOUPLINGSTATE` |
| `p_bStaHomed` | `BOOL` |
| `p_bStaReady` | `BOOL` |
| `p_fStaActAcc` | `LREAL` |
| `p_fStaActPos` | `LREAL` |
| `p_fStaActSpeed` | `LREAL` |
| `p_fStaActTorque` | `LREAL` |
| `p_fStaModuloActPos` | `LREAL` |
| `p_nStaModuloActTurns` | `DINT` |
| `p_nStaNCErrorCode` | `UDINT` |
| `p_pIQAxis` | `POINTER TO AXIS_REF` |
| `p_rstAxisParameterSet` | `REFERENCE TO ST_AxisParameterSet` |
| `p_rstAxisRef` | `REFERENCE TO AXIS_REF` |
| `p_rstAxisStatus` | `REFERENCE TO ST_AxisStatus` |
| `p_stNcToPlc` | `NCTOPLC_AXIS_REF` |
