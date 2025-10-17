[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base.TcPOU)

# CM_Encoder_Base (FUNCTION_BLOCK)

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
| `s_aitfAddOn` | `ARRAY[1..10] OF ITF_CM_ServoAddOn` | `` | Coupled addons |
| `s_nNrOffAddons` | `INT` | `` |  |
| `s_itfConfigEncoder_Base` | `ITF_CM_Encoder_Base_Config` | `s_fbConfigEncoder_Base` | Configuration struct as an interface |
| `s_fbConfigEncoder_Base` | `FB_CM_Encoder_Base_Config` | `` |  |
| `s_itfStatisticsEncoder_Base` | `ITF_CM_Base_Statistics` | `s_fbStatisticsEncoder_Base` | Statistics |
| `s_fbStatisticsEncoder_Base` | `FB_CM_Base_Statistics` | `` |  |
| `s_itfAlarmsEncoder_Base` | `ITF_CM_Encoder_Base_Alarms` | `s_fbAlarmsEncoder_Base` |  |
| `s_fbAlarmsEncoder_Base` | `FB_CM_Encoder_Base_Alarms` | `` |  |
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
| `_m_InitInterfaces` | `BOOL;` |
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
| `m_SetServoCommandError` | `` |
| `m_UpdateAxisState` | `` |
| `m_WritePositionBias` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_anActiveCamTables` | `` |
| `p_astCamtableState` | `` |
| `p_bStaHomed` | `` |
| `p_bStaReady` | `` |
| `p_fStaActAcc` | `` |
| `p_fStaActPos` | `` |
| `p_fStaActSpeed` | `` |
| `p_fStaActTorque` | `` |
| `p_fStaModuloActPos` | `` |
| `p_nStaModuloActTurns` | `` |
| `p_nStaNCErrorCode` | `` |
| `p_pIQAxis` | `POINTER TO AXIS_REF` |
| `p_rstAxisParameterSet` | `` |
| `p_rstAxisRef` | `` |
| `p_rstAxisStatus` | `` |
| `p_stNcToPlc` | `` |
