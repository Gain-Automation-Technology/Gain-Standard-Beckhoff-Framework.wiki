[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/CM_MotorVFD_Lenze_i5xx.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/CM_MotorVFD_Lenze_i5xx.TcPOU)

# CM_MotorVFD_Lenze_i5xx (FUNCTION_BLOCK)

## Description

CM_MotorVFD_Lenze_i5xx can be used for motor controlled by Lenze i5xx VFD's (Variable-frequency drive).
This control module needs as input the configuration (ST_CM_MotorVFD_Lenze_i5x_Config) of the motor controlled by the VFD.
The control module gives as output whether the motor is ready, moving in reverse, moving forward, is at standstill and the velocity of the motor.
This control module also gives the possibility to move the motor forwards, in reverse or stop the motor as well as read/write drive parameters and reset/initialize the drive.

## Declaration

```st
(* CM_MotorVFD_Lenze_i5xx can be used for motor controlled by Lenze i5xx VFD's (Variable-frequency drive).
This control module needs as input the configuration (ST_CM_MotorVFD_Lenze_i5x_Config) of the motor controlled by the VFD.
The control module gives as output whether the motor is ready, moving in reverse, moving forward, is at standstill and the velocity of the motor.
This control module also gives the possibility to move the motor forwards, in reverse or stop the motor as well as read/write drive parameters and reset/initialize the drive.
 *)
FUNCTION_BLOCK CM_MotorVFD_Lenze_i5xx EXTENDS CM_MotorVFD_Base IMPLEMENTS ITF_CM_MotorVFD_Lenze_i5xx
VAR
	// Config
	s_itfConfig			: ITF_CM_MotorVFD_Lenze_i5xx_Config := s_fbConfig;
	{attribute 'hide'}
	s_fbConfig			: FB_CM_MotorVFD_Lenze_i5xx_Config;	// Configuration struct as an function block
	                                                                                                       
	// IO var
	I_stFreqInvToPLC	AT %I* 	: ST_CM_MotorVFD_Lenze_i5xx_Comm_DriveToPlc; 
	Q_stPLCToFreqInv	AT %Q*	: ST_CM_MotorVFD_Lenze_i5xx_Comm_PlcToDrive;
	
	// Communication with drive
	s_stDeviceState		: ST_EcSlaveState;
	s_tonCommTimeout	: TON;
	s_bStaCommOk		: BOOL := FALSE;
	s_bStaDriveInitDone	: BOOL := FALSE;
	s_bStaSlaveStateFault		: BOOL;
	s_nActSlaveStateFault_ID	: UDINT;
	// Var
	s_nIndex				: INT;
	s_fbVelocityScaling		: FB_Scale;
	// Statusses
		

	s_bStaReady				: BOOL;	// Status bit - Ready (drive ready and (drive)init done);
	s_bStaDriveError		: BOOL; // Status bit - Error
	s_bStaDriveWarning		: BOOL; // Status bit - Warning
	s_bStaDriveReady		: BOOL; // Status bit - DriveReady
	s_bStaDriveEnabled		: BOOL; // Status bit - Enabled
	s_bStaQuickStopActive	: BOOL; // Status bit - Quick Stop Active
	s_bStaSafeTorqueOff		: BOOL; // Status bit - Safe torque off (TRUE is inverter disabled)
	// Commands
	s_bCmdEnableDrive		: BOOL;	// Control bit - Enable drive
	s_bCmdResetDrive		: BOOL; // Control bit - Reset
	
	// Statistics
	s_itfStatistics				: ITF_CM_MotorVFD_Lenze_i5xx_Statistics := s_fbStatistics;
	{attribute 'hide'}
	s_fbStatistics				: FB_CM_MotorVFD_Lenze_i5xx_Statistics;
	
	// Alarms 
	s_fbAlmDriveError			: FB_AlarmHandler;
	s_fbAlmDriveWarning			: FB_AlarmHandler;
	s_fbAlmCommFault			: FB_AlarmHandler;
	s_fbAlmSlaveStateFault		: FB_AlarmHandler;
	s_fbAlmDriveInitFault		: FB_AlarmHandler;
	s_fbAlmParamReadFault		: FB_AlarmHandler;
	s_fbAlmParamWriteFault		: FB_AlarmHandler;
	s_fbAlmParamRangeFault		: FB_AlarmHandler; // Warning
	s_fbAlmDriveNotReady		: FB_AlarmHandler;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfConfig` | `ITF_CM_MotorVFD_Lenze_i5xx_Config` | `s_fbConfig` | Config |
| `s_fbConfig` | `FB_CM_MotorVFD_Lenze_i5xx_Config` | `` | Configuration struct as an function block |
| `s_stDeviceState` | `ST_EcSlaveState` | `` | Communication with drive |
| `s_tonCommTimeout` | `TON` | `` |  |
| `s_bStaCommOk` | `BOOL` | `FALSE` |  |
| `s_bStaDriveInitDone` | `BOOL` | `FALSE` |  |
| `s_bStaSlaveStateFault` | `BOOL` | `` |  |
| `s_nActSlaveStateFault_ID` | `UDINT` | `` |  |
| `s_nIndex` | `INT` | `` |  |
| `s_fbVelocityScaling` | `FB_Scale` | `` |  |
| `s_bStaReady` | `BOOL` | `` | Status bit - Ready (drive ready and (drive)init done); |
| `s_bStaDriveError` | `BOOL` | `` | Status bit - Error |
| `s_bStaDriveWarning` | `BOOL` | `` | Status bit - Warning |
| `s_bStaDriveReady` | `BOOL` | `` | Status bit - DriveReady |
| `s_bStaDriveEnabled` | `BOOL` | `` | Status bit - Enabled |
| `s_bStaQuickStopActive` | `BOOL` | `` | Status bit - Quick Stop Active |
| `s_bStaSafeTorqueOff` | `BOOL` | `` | Status bit - Safe torque off (TRUE is inverter disabled) |
| `s_bCmdEnableDrive` | `BOOL` | `` | Control bit - Enable drive |
| `s_bCmdResetDrive` | `BOOL` | `` | Control bit - Reset |
| `s_itfStatistics` | `ITF_CM_MotorVFD_Lenze_i5xx_Statistics` | `s_fbStatistics` | Statistics |
| `s_fbStatistics` | `FB_CM_MotorVFD_Lenze_i5xx_Statistics` | `` |  |
| `s_fbAlmDriveError` | `FB_AlarmHandler` | `` |  |
| `s_fbAlmDriveWarning` | `FB_AlarmHandler` | `` |  |
| `s_fbAlmCommFault` | `FB_AlarmHandler` | `` |  |
| `s_fbAlmSlaveStateFault` | `FB_AlarmHandler` | `` |  |
| `s_fbAlmDriveInitFault` | `FB_AlarmHandler` | `` |  |
| `s_fbAlmParamReadFault` | `FB_AlarmHandler` | `` |  |
| `s_fbAlmParamWriteFault` | `FB_AlarmHandler` | `` |  |
| `s_fbAlmParamRangeFault` | `FB_AlarmHandler` | `` | Warning |
| `s_fbAlmDriveNotReady` | `FB_AlarmHandler` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Alarms` | `` |
| `_m_DriveInit` | `` |
| `_m_DriveReset` | `` |
| `_m_FactoryReset` | `` |
| `_m_GetComState` | `` |
| `_m_Init` | `` |
| `_m_InitInterfaces` | `BOOL;` |
| `_m_Inputs` | `` |
| `_m_Logic` | `` |
| `_m_Outputs` | `` |
| `_m_SaveParameters` | `` |
| `_m_SDOread` | `` |
| `_m_SDOwrite` | `` |
| `_m_States` | `` |
| `m_Jog` | `` |
| `m_ReadParameters` | `` |
| `m_StartFwd` | `` |
| `m_StartRev` | `` |
| `m_WriteParameters` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaReady` | `` |
| `p_itfConfig` | `` |
| `p_itfStatistics` | `` |
