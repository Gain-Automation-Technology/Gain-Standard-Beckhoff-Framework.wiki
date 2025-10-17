[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/CM_MotorDol.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/CM_MotorDol.TcPOU)

# CM_MotorDol (FUNCTION_BLOCK)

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
FUNCTION_BLOCK CM_MotorDol EXTENDS CM_MotorDol_Base IMPLEMENTS ITF_CM_MotorDol
VAR
// Config
	s_itfConfig							: ITF_CM_MotorDol_Config := s_fbConfig;	// Configuration struct as an interface
	{attribute 'hide'}
	s_fbConfig							: FB_CM_MotorDol_Config;

// Statistics
	s_itfStatistics						: ITF_CM_MotorDol_Base_Statistics := s_fbStatistics;
	{attribute 'hide'}
	s_fbStatistics						: FB_CM_MotorDol_Base_Statistics;

	s_fbAlarms							: FB_CM_MotorDol_Alarms;
	s_fbHardware						: FB_CM_MotorDol_Hardware;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` | `ITF_CM_MotorDol_Config` | `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` | `FB_CM_MotorDol_Config` | `` |  |
| `s_itfStatistics` | `ITF_CM_MotorDol_Base_Statistics` | `s_fbStatistics` | Statistics |
| `s_fbStatistics` | `FB_CM_MotorDol_Base_Statistics` | `` |  |
| `s_fbAlarms` | `FB_CM_MotorDol_Alarms` | `` |  |
| `s_fbHardware` | `FB_CM_MotorDol_Hardware` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Alarms` | `` |
| `_m_Init` | `` |
| `_m_InitInterfaces` | `BOOL;` |
| `_m_Inputs` | `` |
| `_m_Outputs` | `` |
| `_m_States` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfAlarms` | `` |
| `p_itfConfig` | `` |
| `p_itfHardware` | `` |
| `p_itfStatistics` | `` |
