[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_ServoEL72xx/CM_ServoEL72XX.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_ServoEL72xx/CM_ServoEL72XX.TcPOU)

# CM_ServoEL72XX (FUNCTION_BLOCK)

## Description

CM_ServoAX5000 is used to control AX8000 series Servo Drives.
This control module extends the CM_Servo_Base and therefore inherits the properties and functionalities of CM_Servo_Base.

## Declaration

```st
(* CM_ServoAX5000 is used to control AX8000 series Servo Drives.
This control module extends the CM_Servo_Base and therefore inherits the properties and functionalities of CM_Servo_Base.
*)
FUNCTION_BLOCK CM_ServoEL72XX EXTENDS CM_Servo_Base IMPLEMENTS ITF_CM_ServoEL72XX
VAR
// Config
	s_itfConfig							: ITF_CM_ServoEL72XX_Config := s_fbConfig;	// Configuration struct as an interface
	{attribute 'hide'}
	s_fbConfig							: FB_CM_ServoEL72XX_Config;

// Statistics
	s_itfStatistics						: ITF_CM_Base_Statistics := s_fbStatistics;
	{attribute 'hide'}
	s_fbStatistics						: FB_CM_Base_Statistics;

// Alarms
	s_itfAlarms							: ITF_CM_ServoEL72xx_Alarms := s_fbAlarms;
	{attribute 'hide'}
	s_fbAlarms							: FB_CM_ServoEL72xx_Alarms;

	s_fbHardware						: FB_CM_ServoEL72xx_Hardware;

	//Brake control
	s_bForceLockBrake					: BOOL;
	s_bForceUnLockBrake					: BOOL;
	s_bExecuteBrakeRelease				: BOOL;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` | `ITF_CM_ServoEL72XX_Config` | `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` | `FB_CM_ServoEL72XX_Config` | `` |  |
| `s_itfStatistics` | `ITF_CM_Base_Statistics` | `s_fbStatistics` | Statistics |
| `s_fbStatistics` | `FB_CM_Base_Statistics` | `` |  |
| `s_itfAlarms` | `ITF_CM_ServoEL72xx_Alarms` | `s_fbAlarms` |  |
| `s_fbAlarms` | `FB_CM_ServoEL72xx_Alarms` | `` |  |
| `s_fbHardware` | `FB_CM_ServoEL72xx_Hardware` | `` |  |
| `s_bForceLockBrake` | `BOOL` | `` | Brake control |
| `s_bForceUnLockBrake` | `BOOL` | `` |  |
| `s_bExecuteBrakeRelease` | `BOOL` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Alarms` | `` |
| `_m_BrakeControl` | `` |
| `_m_Init` | `` |
| `_m_InitInterfaces` | `BOOL;` |
| `_m_Inputs` | `` |
| `m_BrakeLock` | `` |
| `m_BrakeUnLock` | `` |
| `m_Home` | `` |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaBrakeUnlocked` | `` |
| `p_fStaActTorque` | `` |
| `p_itfAlarms` | `` |
| `p_itfConfig` | `` |
| `p_itfHardware` | `` |
| `p_itfStaReferenceSensor` | `` |
| `p_itfStatistics` | `` |
| `p_nStaDriveErrorCode` | `` |
