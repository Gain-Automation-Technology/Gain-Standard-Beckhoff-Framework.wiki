[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/System/FB_System.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/System/FB_System.TcPOU)

# FB_System (FUNCTION_BLOCK)

## Description

System variables such as xHz pulses, system times and dates for easy use throughout the project
No return value

## Declaration

```st
(* System variables such as xHz pulses, system times and dates for easy use throughout the project
No return value *)
FUNCTION_BLOCK FB_System EXTENDS FB_Base
VAR_INPUT
END_VAR
VAR_OUTPUT
END_VAR
VAR_IN_OUT
END_VAR
VAR
	// Local var
	s_nIndex				: INT;	

	s_fbCurTaskIndex		: GETCURTASKINDEX; 	(* Beckhoff FB *)
	s_fbGETSYSTEMTIME		: GETSYSTEMTIME;	(* Beckhoff FB *)
	s_tFileTime				: T_FileTime;
	s_nTaskIndex			: BYTE;
	
	s_fbFlashPulse500mHz	: FB_FlashPulse;
	s_fbFlashPulse1Hz		: FB_FlashPulse;
	s_fbFlashPulse2Hz		: FB_FlashPulse;
	s_fbFlashPulse4Hz		: FB_FlashPulse;
	
	s_wLastMinute			: WORD;

	// EtherCAT Master Diagnosis
	s_fbEthercatMasterInfo			: ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF FB_EthercatMasterInfo;

	
	// System time
	s_nSecondsSinceStart			: UDINT;
	s_tmTaskCycleTime				: TIME;
	s_dtLocalSystemTime				: DT;
	s_stLocalTime					: TIMESTRUCT;		(* year/month/day/hour/minute/second/ms *)
	s_sLocalDateYYYYMMDD			: STRING;
	s_sLocalTimeHHMMSS				: STRING;
	s_sHmiFormatDateTime			: STRING;
	
	// Pulses
	s_bPulse500mHz					: BOOL;			(* Flash pulse at 0.5 Hz *)
	s_bPulse1Hz						: BOOL;			(* Flash pulse at 1 Hz *)
	s_bPulse2Hz						: BOOL;			(* Flash pulse at 2 Hz *)
	s_bPulse4Hz						: BOOL;			(* Flash pulse at 4 Hz *)
	// Pulses One-Shot-Rising
	s_bOsrMinute					: BOOL;			(* Trigger one-shot at 1 Minute *)
	s_bOsr500mHz					: BOOL;			(* Trigger one-shot at 0.5 Hz *)
	s_bOsr1Hz						: BOOL;			(* Trigger one-shot at 1 Hz *)
	s_bOsr2Hz						: BOOL;			(* Trigger one-shot at 2 Hz *)
	s_bOsr4Hz						: BOOL;			(* Trigger one-shot at 4 Hz *)
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_nIndex` | `INT` | `` |  |
| `s_fbCurTaskIndex` | `GETCURTASKINDEX` | `` | Beckhoff FB |
| `s_fbGETSYSTEMTIME` | `GETSYSTEMTIME` | `` | Beckhoff FB |
| `s_tFileTime` | `T_FileTime` | `` |  |
| `s_nTaskIndex` | `BYTE` | `` |  |
| `s_fbFlashPulse500mHz` | `FB_FlashPulse` | `` |  |
| `s_fbFlashPulse1Hz` | `FB_FlashPulse` | `` |  |
| `s_fbFlashPulse2Hz` | `FB_FlashPulse` | `` |  |
| `s_fbFlashPulse4Hz` | `FB_FlashPulse` | `` |  |
| `s_wLastMinute` | `WORD` | `` |  |
| `s_fbEthercatMasterInfo` | `ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF FB_EthercatMasterInfo` | `` | EtherCAT Master Diagnosis |
| `s_nSecondsSinceStart` | `UDINT` | `` | System time |
| `s_tmTaskCycleTime` | `TIME` | `` |  |
| `s_dtLocalSystemTime` | `DT` | `` |  |
| `s_stLocalTime` | `TIMESTRUCT` | `` | year/month/day/hour/minute/second/ms |
| `s_sLocalDateYYYYMMDD` | `STRING` | `` |  |
| `s_sLocalTimeHHMMSS` | `STRING` | `` |  |
| `s_sHmiFormatDateTime` | `STRING` | `` |  |
| `s_bPulse500mHz` | `BOOL` | `` | Flash pulse at 0.5 Hz |
| `s_bPulse1Hz` | `BOOL` | `` | Flash pulse at 1 Hz |
| `s_bPulse2Hz` | `BOOL` | `` | Flash pulse at 2 Hz |
| `s_bPulse4Hz` | `BOOL` | `` | Flash pulse at 4 Hz |
| `s_bOsrMinute` | `BOOL` | `` | Trigger one-shot at 1 Minute |
| `s_bOsr500mHz` | `BOOL` | `` | Trigger one-shot at 0.5 Hz |
| `s_bOsr1Hz` | `BOOL` | `` | Trigger one-shot at 1 Hz |
| `s_bOsr2Hz` | `BOOL` | `` | Trigger one-shot at 2 Hz |
| `s_bOsr4Hz` | `BOOL` | `` | Trigger one-shot at 4 Hz |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_anEcMasterCfgSlaveCount` | `` |
| `p_anEcMasterDeviceId` | `` |
| `p_asEcMasterAmsNetId` | `` |
| `p_bLicense_Valid` | `` |
| `p_bPulse1Hz` | `` |
| `p_bPulse2Hz` | `` |
| `p_bPulse4Hz` | `` |
| `p_bPulse500mHz` | `` |
| `p_bTriggerOsr1Hz` | `` |
| `p_bTriggerOsr2Hz` | `` |
| `p_bTriggerOsr4Hz` | `` |
| `p_bTriggerOsr500mHz` | `` |
| `p_bTriggerOsrMinute` | `` |
| `p_dtLocalSystemTime` | `` |
| `p_sHmiFormatDateTime` | `` |
| `p_sLocalDateYYYYMMDD` | `` |
| `p_sLocalTimeHHMMSS` | `` |
| `p_stLocalTime` | `` |
| `p_tmLicense_TimeTillShutDown` | `` |
| `p_tmTaskCycleTime` | `` |
