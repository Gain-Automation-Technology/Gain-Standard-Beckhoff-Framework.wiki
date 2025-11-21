[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_System (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/1_Management_Layer/System/FB_System.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/System/FB_System.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `m_Main` | Method | `` | | Main method of the FB |
| `p_anEcMasterCfgSlaveCount` | Property | `ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF UINT` | | Property to get number of configured slaves for the EtherCAT Masters. |
| `p_anEcMasterDeviceId` | Property | `ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF UINT` | | Property to get device ID's of the EtherCAT Masters. |
| `p_asEcMasterAmsNetId` | Property | `ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF T_AmsNetId` | | Property to get AMS net ID's of the EtherCAT Masters. |
| `p_bPulse1Hz` | Property | `BOOL` | | Property to get s_bPulse1Hz (Flash pulse at 1 Hz). |
| `p_bPulse2Hz` | Property | `BOOL` | | Property to get s_bPulse2Hz (Flash pulse at 2 Hz). |
| `p_bPulse4Hz` | Property | `BOOL` | | Property to get s_bPulse4Hz (Flash pulse at 4 Hz). |
| `p_bPulse500mHz` | Property | `BOOL` | | Property to get s_bPulse500mHz (Flash pulse at 0.5 Hz). |
| `p_bTriggerOsr1Hz` | Property | `BOOL` | | Property to get s_bOsr1Hz (Trigger one-shot at 1 Hz). |
| `p_bTriggerOsr2Hz` | Property | `BOOL` | | Property to get s_bOsr2Hz (Trigger one-shot at 2 Hz). |
| `p_bTriggerOsr4Hz` | Property | `BOOL` | | Property to get s_bOsr4Hz (Trigger one-shot at 4 Hz). |
| `p_bTriggerOsr500mHz` | Property | `BOOL` | | Property to get s_bOsr500mHz (Trigger one-shot at 0.5 Hz). |
| `p_bTriggerOsrMinute` | Property | `BOOL` | | Property to get s_bOsrMinute(Trigger One-Shot at one minute). |
| `p_dtLocalSystemTime` | Property | `DT` | | Property to get s_dtLocalSystemTime. |
| `p_sHmiFormatDateTime` | Property | `STRING` | | Property to get s_sHmiFormatDateTime. |
| `p_sLocalDateYYYYMMDD` | Property | `STRING` | | Property to get local date (YYYYMMDD). |
| `p_sLocalTimeHHMMSS` | Property | `STRING` | | Property to get local time (HHMMSS). |
| `p_stLocalTime` | Property | `TIMESTRUCT` | | Property to get local time (year/month/day/hour/minute/second/ms). |
| `p_tmTaskCycleTime` | Property | `TIME` | | Property to get the task cycle time. |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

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
{warning 'MCO TODO'}
//	s_fbEthercatMasterInfo			: ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF FB_EthercatMasterInfo;

	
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
| `s_fbFlashPulse500mHz` | [FB_FlashPulse](FB_FlashPulse-%28POU%29-GSBF_Common) | `` |  |
| `s_fbFlashPulse1Hz` | [FB_FlashPulse](FB_FlashPulse-%28POU%29-GSBF_Common) | `` |  |
| `s_fbFlashPulse2Hz` | [FB_FlashPulse](FB_FlashPulse-%28POU%29-GSBF_Common) | `` |  |
| `s_fbFlashPulse4Hz` | [FB_FlashPulse](FB_FlashPulse-%28POU%29-GSBF_Common) | `` |  |
| `s_wLastMinute` | `WORD` | `` |  |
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
| `p_anEcMasterCfgSlaveCount` | `ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF UINT` |
| `p_anEcMasterDeviceId` | `ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF UINT` |
| `p_asEcMasterAmsNetId` | `ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF T_AmsNetId` |
| `p_bPulse1Hz` | `BOOL` |
| `p_bPulse2Hz` | `BOOL` |
| `p_bPulse4Hz` | `BOOL` |
| `p_bPulse500mHz` | `BOOL` |
| `p_bTriggerOsr1Hz` | `BOOL` |
| `p_bTriggerOsr2Hz` | `BOOL` |
| `p_bTriggerOsr4Hz` | `BOOL` |
| `p_bTriggerOsr500mHz` | `BOOL` |
| `p_bTriggerOsrMinute` | `BOOL` |
| `p_dtLocalSystemTime` | `DT` |
| `p_sHmiFormatDateTime` | `STRING` |
| `p_sLocalDateYYYYMMDD` | `STRING` |
| `p_sLocalTimeHHMMSS` | `STRING` |
| `p_stLocalTime` | `TIMESTRUCT` |
| `p_tmTaskCycleTime` | `TIME` |
