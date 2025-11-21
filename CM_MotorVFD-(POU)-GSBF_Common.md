[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# CM_MotorVFD (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_fActCurrent` | Property | `LREAL` | | Actual speed |
| `p_fActSpeed` | Property | `LREAL` | | Actual speed |
| `p_fReqRampDown` | Property | `LREAL` | | Ramp up time in seconds from minimum output value to maximum output value |
| `p_fReqRampUp` | Property | `LREAL` | | Ramp up time in seconds from minimum output value to maximum output value |
| `p_fReqSpeed` | Property | `LREAL` | | Set speed to drive |
| `p_itfAlarms` | Property | `ITF_CM_MotorVFD_Alarms` | | Gets the interface to the alarms |
| `p_itfConfig` | Property | `ITF_CM_MotorVFD_Config` | | Gets the interface to the configuration |
| `p_itfHardware` | Property | `ITF_CM_MotorVFD_Hardware` | | Gets the interface to the hardware |
| `p_itfStatistics` | Property | `ITF_CM_Motor_Base_Statistics` | | Gets the interface to the Statistics |
| `m_StartFwd` | Method | `` | CM_Motor_Base | Start moving the motor forward.
Returns TRUE when motor is running forward |
| `m_StartRev` | Method | `` | CM_Motor_Base | Start moving the motor in reverse
Returns TRUE if motor is running in reverse |
| `m_Stop` | Method | `` | CM_Motor_Base | Stop the motor. 
Returns TRUE if motor has stopped. |
| `m_AddHmi` | Method | `ITF_Hmi_Base` | FB_CM_Base | Method to add HMI.
Returns TRUE if HMI is added. |
| `m_Main` | Method | `` | FB_CM_Base | Main method of the FB |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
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
FUNCTION_BLOCK CM_MotorVFD EXTENDS CM_Motor_Base IMPLEMENTS ITF_CM_MotorVFD
VAR
// Config
	s_itfConfig							: ITF_CM_MotorVFD_Config := s_fbConfig;	// Configuration struct as an interface
	{attribute 'hide'}
	s_fbConfig							: FB_CM_MotorVFD_Config;

// Statistics
	s_itfStatistics						: ITF_CM_Motor_Base_Statistics := s_fbStatistics;
	{attribute 'hide'}
	s_fbStatistics						: FB_CM_Motor_Base_Statistics;

	s_fbAlarms							: FB_CM_MotorVFD_Alarms;
	s_fbHardware						: FB_CM_MotorVFD_Hardware;
	
	{attribute 'hide'}
	s_fReqSpeed							: LREAL;
	{attribute 'hide'}
	s_fReqRampUp						: LREAL;
	{attribute 'hide'}
	s_fReqRampDown						: LREAL;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` | [ITF_CM_MotorVFD_Config](ITF_CM_MotorVFD_Config-%28ITF%29-GSBF_Common) | `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` | [FB_CM_MotorVFD_Config](FB_CM_MotorVFD_Config-%28POU%29-GSBF_Common) | `` |  |
| `s_itfStatistics` | [ITF_CM_Motor_Base_Statistics](ITF_CM_Motor_Base_Statistics-%28ITF%29-GSBF_Common) | `s_fbStatistics` | Statistics |
| `s_fbStatistics` | [FB_CM_Motor_Base_Statistics](FB_CM_Motor_Base_Statistics-%28POU%29-GSBF_Common) | `` |  |
| `s_fbAlarms` | [FB_CM_MotorVFD_Alarms](FB_CM_MotorVFD_Alarms-%28POU%29-GSBF_Common) | `` |  |
| `s_fbHardware` | [FB_CM_MotorVFD_Hardware](FB_CM_MotorVFD_Hardware-%28POU%29-GSBF_Common) | `` |  |
| `s_fReqSpeed` | `LREAL` | `` |  |
| `s_fReqRampUp` | `LREAL` | `` |  |
| `s_fReqRampDown` | `LREAL` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Alarms` | `` |
| `_m_Init` | `` |
| `_m_InitInterfaces` | `BOOL` |
| `_m_Inputs` | `` |
| `_m_Outputs` | `` |
| `_m_States` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_fActCurrent` | `LREAL` |
| `p_fActSpeed` | `LREAL` |
| `p_fReqRampDown` | `LREAL` |
| `p_fReqRampUp` | `LREAL` |
| `p_fReqSpeed` | `LREAL` |
| `p_itfAlarms` | `ITF_CM_MotorVFD_Alarms` |
| `p_itfConfig` | `ITF_CM_MotorVFD_Config` |
| `p_itfHardware` | `ITF_CM_MotorVFD_Hardware` |
| `p_itfStatistics` | `ITF_CM_Motor_Base_Statistics` |
