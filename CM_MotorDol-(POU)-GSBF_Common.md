[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# CM_MotorDol (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/CM_MotorDol.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/CM_MotorDol.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_itfAlarms` | Property | `ITF_CM_MotorDol_Alarms` | | Gets the interface to the alarms |
| `p_itfConfig` | Property | `ITF_CM_MotorDol_Config` | | Gets the interface to the configuration |
| `p_itfHardware` | Property | `ITF_CM_MotorDol_Hardware` | | Gets the interface to the hardware |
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
FUNCTION_BLOCK CM_MotorDol EXTENDS CM_Motor_Base IMPLEMENTS ITF_CM_MotorDol
VAR
// Config
	s_itfConfig							: ITF_CM_MotorDol_Config := s_fbConfig;	// Configuration struct as an interface
	{attribute 'hide'}
	s_fbConfig							: FB_CM_MotorDol_Config;

// Statistics
	s_itfStatistics						: ITF_CM_Motor_Base_Statistics := s_fbStatistics;
	{attribute 'hide'}
	s_fbStatistics						: FB_CM_Motor_Base_Statistics;

	s_fbAlarms							: FB_CM_MotorDol_Alarms;
	s_fbHardware						: FB_CM_MotorDol_Hardware;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` | [ITF_CM_MotorDol_Config](ITF_CM_MotorDol_Config-%28ITF%29-GSBF_Common) | `s_fbConfig` | Configuration struct as an interface |
| `s_fbConfig` | [FB_CM_MotorDol_Config](FB_CM_MotorDol_Config-%28POU%29-GSBF_Common) | `` |  |
| `s_itfStatistics` | [ITF_CM_Motor_Base_Statistics](ITF_CM_Motor_Base_Statistics-%28ITF%29-GSBF_Common) | `s_fbStatistics` | Statistics |
| `s_fbStatistics` | [FB_CM_Motor_Base_Statistics](FB_CM_Motor_Base_Statistics-%28POU%29-GSBF_Common) | `` |  |
| `s_fbAlarms` | [FB_CM_MotorDol_Alarms](FB_CM_MotorDol_Alarms-%28POU%29-GSBF_Common) | `` |  |
| `s_fbHardware` | [FB_CM_MotorDol_Hardware](FB_CM_MotorDol_Hardware-%28POU%29-GSBF_Common) | `` |  |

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
| `p_itfAlarms` | `ITF_CM_MotorDol_Alarms` |
| `p_itfConfig` | `ITF_CM_MotorDol_Config` |
| `p_itfHardware` | `ITF_CM_MotorDol_Hardware` |
| `p_itfStatistics` | `ITF_CM_Motor_Base_Statistics` |

---
## Implementation Notes
---
## Example Usage

```st
// Example: Start the motor in DOL mode
CM_MotorDol.Start();
```

This demonstrates how to invoke the Start method for the CM_MotorDol control module in your TwinCAT project.
---
// ...existing content...