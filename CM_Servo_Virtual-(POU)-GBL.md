[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Servo_Virtual/CM_Servo_Virtual.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_Servo_Virtual/CM_Servo_Virtual.TcPOU)

# CM_Servo_Virtual (FUNCTION_BLOCK)

## Description

CM_Servo_Virtual is used as an virtual servo.
This control module extends the CM_Servo_Base and therefore inherits the properties and functionalities of CM_Servo_Base.

## Declaration

```st
(* CM_Servo_Virtual is used as an virtual servo.
This control module extends the CM_Servo_Base and therefore inherits the properties and functionalities of CM_Servo_Base.
*)
FUNCTION_BLOCK CM_Servo_Virtual EXTENDS CM_Servo_Base IMPLEMENTS ITF_CM_Servo_Virtual
VAR
// Config
	s_itfConfig							: ITF_CM_Servo_Virtual_Config := s_fbConfig;	// Configuration struct as an interface
	{attribute 'hide'}
	s_fbConfig							: FB_CM_Servo_Virtual_Config;

// Statistics
	s_itfStatistics						: ITF_CM_Base_Statistics := s_fbStatistics;
	{attribute 'hide'}
	s_fbStatistics						: FB_CM_Base_Statistics;

// Alarms
	s_itfAlarms							: ITF_CM_Servo_Virtual_Alarms := s_fbAlarms;
	{attribute 'hide'}
	s_fbAlarms							: FB_CM_Servo_Virtual_Alarms;

	s_fbHardware						: FB_CM_Servo_Virtual_Hardware;

END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` | `ITF_CM_Servo_Virtual_Config` | `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` | `FB_CM_Servo_Virtual_Config` | `` |  |
| `s_itfStatistics` | `ITF_CM_Base_Statistics` | `s_fbStatistics` | Statistics |
| `s_fbStatistics` | `FB_CM_Base_Statistics` | `` |  |
| `s_itfAlarms` | `ITF_CM_Servo_Virtual_Alarms` | `s_fbAlarms` |  |
| `s_fbAlarms` | `FB_CM_Servo_Virtual_Alarms` | `` |  |
| `s_fbHardware` | `FB_CM_Servo_Virtual_Hardware` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_InitInterfaces` | `BOOL;` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfAlarms` | `` |
| `p_itfConfig` | `` |
| `p_itfHardware` | `` |
| `p_itfStatistics` | `` |
