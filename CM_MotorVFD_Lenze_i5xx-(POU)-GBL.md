[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD_Lenze_i5xx/CM_MotorVFD_Lenze_i5xx.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD_Lenze_i5xx/CM_MotorVFD_Lenze_i5xx.TcPOU)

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
FUNCTION_BLOCK CM_MotorVFD_Lenze_i5xx EXTENDS FB_CM_Base IMPLEMENTS ITF_CM_MotorVFD_Lenze_i5xx
VAR_INPUT
	i_stConfig		: ST_CM_MotorVFD_Lenze_i5xx_Config;	// Reference to configuration of ST_CM_MotorVFD_Lenze_i5x_Config
END_VAR
VAR_OUTPUT
	q_bStaReady					: BOOL;		// Motor is ready to move 
	q_bStaMovingFwd				: BOOL;		// Motor is moving forward 
	q_bStaMovingRev				: BOOL;		// Motor is moving reverse 
	q_bStaStandstill			: BOOL;		// Motor is not moving
	q_bStaRunAtVelocity			: BOOL;		// Motor is moving at commanded speed
	q_fActVelo					: LREAL;	// Motor speed (Absolute number)
END_VAR
VAR
	I_stFreqInvToPLC	AT %I* 	: ST_CM_MotorVFD_Lenze_i5xx_Comm_DriveToPlc; 
	Q_stPLCToFreqInv	AT %Q*	: ST_CM_MotorVFD_Lenze_i5xx_Comm_PlcToDrive;
	
	s_stDeviceState		: ST_EcSlaveState;
	s_tonCommTimeout	: TON;
	s_bStaCommOk		: BOOL := FALSE;
	s_bStaDriveInitDone	: BOOL := FALSE;
	s_bStaSlaveStateFault		: BOOL;
	s_nActSlaveStateFault_ID	: UDINT;
	
	s_nIndex			: INT;
	
	s_fActVelo_Absolute		: LREAL;
	s_fActVelo_Directional	: LREAL;
	s_fCmdVelo_Absolute		: LREAL;
	s_fCmdVelo_Directional	: LREAL;
	s_fbVelocityScaling		: FB_Scale;
	
	s_bStaRunAtVelocity		: BOOL;	// Status motor is running at wanted speed
	s_bStaDriveError		: BOOL; // Status bit - Error
	s_bStaDriveWarning		: BOOL; // Status bit - Warning
	s_bStaDriveReady		: BOOL; // Status bit - Ready
	s_bStaDriveEnabled		: BOOL; // Status bit - Enabled
	s_bStaQuickStopActive	: BOOL; // Status bit - Quick Stop Active
	s_bStaStandstill		: BOOL; // Status bit - Speed is equal to zero
	s_bStaReversedDirection	: BOOL; // Status bit - Direction reversed
	s_bStaSafeTorqueOff		: BOOL; // Status bit - Safe torque off (TRUE is inverter disabled)
	
	s_bCmdEnableDrive		: BOOL;	// Control bit - Enable drive
	s_bCmdQuickStop			: BOOL; // Control bit - Quick stop
	s_bCmdRun				: BOOL; // Control bit - Run
	s_bCmdJog				: BOOL; // Control bit - Jog
	s_bCmdResetDrive		: BOOL; // Control bit - Reset
	s_bCmdReverseDirection	: BOOL; // Control bit - invert direction 

	s_tCfgDriveStartUpTime	: TIME := T#5S;	// Startup time for drive (Delay on Com Error)
	
	// Statistics
	s_stStatistics				: ST_CM_MotorVFD_Lenze_i5xx_Statistics;
	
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
	s_fbAlmReverseNotAllowed	: FB_AlarmHandler; // Warning
	s_fbAlmInvalidVelocity		: FB_AlarmHandler; // Warning
END_VAR
```

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaReady` | `BOOL` | `` | Motor is ready to move |
| `q_bStaMovingFwd` | `BOOL` | `` | Motor is moving forward |
| `q_bStaMovingRev` | `BOOL` | `` | Motor is moving reverse |
| `q_bStaStandstill` | `BOOL` | `` | Motor is not moving |
| `q_bStaRunAtVelocity` | `BOOL` | `` | Motor is moving at commanded speed |
| `q_fActVelo` | `LREAL` | `` | Motor speed (Absolute number) |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_stConfig` | [ST_CM_MotorVFD_Lenze_i5xx_Config](ST_CM_MotorVFD_Lenze_i5xx_Config-%28DUT%29-GBL) | `` | Reference to configuration of ST_CM_MotorVFD_Lenze_i5x_Config |
| `s_stDeviceState` | `ST_EcSlaveState` | `` |  |
| `s_tonCommTimeout` | `TON` | `` |  |
| `s_bStaCommOk` | `BOOL` | `FALSE` |  |
| `s_bStaDriveInitDone` | `BOOL` | `FALSE` |  |
| `s_bStaSlaveStateFault` | `BOOL` | `` |  |
| `s_nActSlaveStateFault_ID` | `UDINT` | `` |  |
| `s_nIndex` | `INT` | `` |  |
| `s_fActVelo_Absolute` | `LREAL` | `` |  |
| `s_fActVelo_Directional` | `LREAL` | `` |  |
| `s_fCmdVelo_Absolute` | `LREAL` | `` |  |
| `s_fCmdVelo_Directional` | `LREAL` | `` |  |
| `s_fbVelocityScaling` | `FB_Scale` | `` |  |
| `s_bStaRunAtVelocity` | `BOOL` | `` | Status motor is running at wanted speed |
| `s_bStaDriveError` | `BOOL` | `` | Status bit - Error |
| `s_bStaDriveWarning` | `BOOL` | `` | Status bit - Warning |
| `s_bStaDriveReady` | `BOOL` | `` | Status bit - Ready |
| `s_bStaDriveEnabled` | `BOOL` | `` | Status bit - Enabled |
| `s_bStaQuickStopActive` | `BOOL` | `` | Status bit - Quick Stop Active |
| `s_bStaStandstill` | `BOOL` | `` | Status bit - Speed is equal to zero |
| `s_bStaReversedDirection` | `BOOL` | `` | Status bit - Direction reversed |
| `s_bStaSafeTorqueOff` | `BOOL` | `` | Status bit - Safe torque off (TRUE is inverter disabled) |
| `s_bCmdEnableDrive` | `BOOL` | `` | Control bit - Enable drive |
| `s_bCmdQuickStop` | `BOOL` | `` | Control bit - Quick stop |
| `s_bCmdRun` | `BOOL` | `` | Control bit - Run |
| `s_bCmdJog` | `BOOL` | `` | Control bit - Jog |
| `s_bCmdResetDrive` | `BOOL` | `` | Control bit - Reset |
| `s_bCmdReverseDirection` | `BOOL` | `` | Control bit - invert direction |
| `s_tCfgDriveStartUpTime` | `TIME` | `T#5S` | Startup time for drive (Delay on Com Error) |
| `s_stStatistics` | [ST_CM_MotorVFD_Lenze_i5xx_Statistics](ST_CM_MotorVFD_Lenze_i5xx_Statistics-%28DUT%29-GBL) | `` | Statistics |
| `s_fbAlmDriveError` | `FB_AlarmHandler` | `` |  |
| `s_fbAlmDriveWarning` | `FB_AlarmHandler` | `` |  |
| `s_fbAlmCommFault` | `FB_AlarmHandler` | `` |  |
| `s_fbAlmSlaveStateFault` | `FB_AlarmHandler` | `` |  |
| `s_fbAlmDriveInitFault` | `FB_AlarmHandler` | `` |  |
| `s_fbAlmParamReadFault` | `FB_AlarmHandler` | `` |  |
| `s_fbAlmParamWriteFault` | `FB_AlarmHandler` | `` |  |
| `s_fbAlmParamRangeFault` | `FB_AlarmHandler` | `` | Warning |
| `s_fbAlmDriveNotReady` | `FB_AlarmHandler` | `` |  |
| `s_fbAlmReverseNotAllowed` | `FB_AlarmHandler` | `` | Warning |
| `s_fbAlmInvalidVelocity` | `FB_AlarmHandler` | `` | Warning |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Alarms` | `` |
| `_m_DriveInit` | `` |
| `_m_DriveReset` | `` |
| `_m_FactoryReset` | `` |
| `_m_GetComState` | `` |
| `_m_Init` | `` |
| `_m_Inputs` | `` |
| `_m_Logic` | `` |
| `_m_Outputs` | `` |
| `_m_SaveParameters` | `` |
| `_m_SDOread` | `` |
| `_m_SDOwrite` | `` |
| `_m_Statistics` | `` |
| `m_Jog` | `` |
| `m_Main` | `` |
| `m_ReadParameters` | `` |
| `m_StartFwd` | `` |
| `m_StartRev` | `` |
| `m_StatisticsReset` | `` |
| `m_Stop` | `` |
| `m_WriteParameters` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bStaEnable` | `` |
| `p_bStaMovingFwd` | `` |
| `p_bStaMovingRev` | `` |
| `p_bStaReady` | `` |
| `p_bStaRunAtVelocity` | `` |
| `p_bStaStandstill` | `` |
| `p_fStaActVelo` | `` |
| `p_rstConfig` | `` |
| `p_rstStatistics` | `` |
