
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/System/FB_System.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/System/FB_System.TcPOU)

# FB_System (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_System {
        +m_Main()
        +p_anEcMasterCfgSlaveCount
        +p_anEcMasterDeviceId
        +p_asEcMasterAmsNetId
        +p_bPulse1Hz
        +p_bPulse2Hz
        +p_bPulse4Hz
        +p_bPulse500mHz
        +p_bTriggerOsr1Hz
        +p_bTriggerOsr2Hz
        +p_bTriggerOsr4Hz
        +p_bTriggerOsr500mHz
        +p_bTriggerOsrMinute
        +p_dtLocalSystemTime
        +p_sHmiFormatDateTime
        +p_sLocalDateYYYYMMDD
        +p_sLocalTimeHHMMSS
        +p_stLocalTime
        +p_tmTaskCycleTime
        +p_sInstancePath : FB_Base
        +s_nIndex : INT
        +s_fbCurTaskIndex : GETCURTASKINDEX
        +s_fbGETSYSTEMTIME : GETSYSTEMTIME
        +s_tFileTime : T_FileTime
        +s_nTaskIndex : BYTE
        +s_fbFlashPulse500mHz : FB_FlashPulse
        +s_fbFlashPulse1Hz : FB_FlashPulse
        +s_fbFlashPulse2Hz : FB_FlashPulse
        +s_fbFlashPulse4Hz : FB_FlashPulse
        +s_wLastMinute : WORD
        +s_nSecondsSinceStart : UDINT
        +s_tmTaskCycleTime : TIME
        +s_dtLocalSystemTime : DT
        +s_stLocalTime : TIMESTRUCT
        +s_sLocalDateYYYYMMDD : STRING
        +s_sLocalTimeHHMMSS : STRING
        +s_sHmiFormatDateTime : STRING
        +s_bPulse500mHz : BOOL
        +s_bPulse1Hz : BOOL
        +s_bPulse2Hz : BOOL
        +s_bPulse4Hz : BOOL
        +s_bOsrMinute : BOOL
        +s_bOsr500mHz : BOOL
        +s_bOsr1Hz : BOOL
        +s_bOsr2Hz : BOOL
        +s_bOsr4Hz : BOOL
    }

    class FB_Base {
    }

    FB_System --|> FB_Base : extends
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | FB_System | Main method of the FB |
| p_anEcMasterCfgSlaveCount | Property | ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF UINT | FB_System | Property to get number of configured slaves for the EtherCAT Masters. |
| p_anEcMasterDeviceId | Property | ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF UINT | FB_System | Property to get device ID's of the EtherCAT Masters. |
| p_asEcMasterAmsNetId | Property | ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF T_AmsNetId | FB_System | Property to get AMS net ID's of the EtherCAT Masters. |
| p_bPulse1Hz | Property | BOOL | FB_System | Property to get s_bPulse1Hz (Flash pulse at 1 Hz). |
| p_bPulse2Hz | Property | BOOL | FB_System | Property to get s_bPulse2Hz (Flash pulse at 2 Hz). |
| p_bPulse4Hz | Property | BOOL | FB_System | Property to get s_bPulse4Hz (Flash pulse at 4 Hz). |
| p_bPulse500mHz | Property | BOOL | FB_System | Property to get s_bPulse500mHz (Flash pulse at 0.5 Hz). |
| p_bTriggerOsr1Hz | Property | BOOL | FB_System | Property to get s_bOsr1Hz (Trigger one-shot at 1 Hz). |
| p_bTriggerOsr2Hz | Property | BOOL | FB_System | Property to get s_bOsr2Hz (Trigger one-shot at 2 Hz). |
| p_bTriggerOsr4Hz | Property | BOOL | FB_System | Property to get s_bOsr4Hz (Trigger one-shot at 4 Hz). |
| p_bTriggerOsr500mHz | Property | BOOL | FB_System | Property to get s_bOsr500mHz (Trigger one-shot at 0.5 Hz). |
| p_bTriggerOsrMinute | Property | BOOL | FB_System | Property to get s_bOsrMinute(Trigger One-Shot at one minute). |
| p_dtLocalSystemTime | Property | DT | FB_System | Property to get s_dtLocalSystemTime. |
| p_sHmiFormatDateTime | Property | STRING | FB_System | Property to get s_sHmiFormatDateTime. |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |
| p_sLocalDateYYYYMMDD | Property | STRING | FB_System | Property to get local date (YYYYMMDD). |
| p_sLocalTimeHHMMSS | Property | STRING | FB_System | Property to get local time (HHMMSS). |
| p_stLocalTime | Property | TIMESTRUCT | FB_System | Property to get local time (year/month/day/hour/minute/second/ms). |
| p_tmTaskCycleTime | Property | TIME | FB_System | Property to get the task cycle time. |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_nIndex` | `INT` |  |
| `s_fbCurTaskIndex` | `GETCURTASKINDEX` | Beckhoff FB |
| `s_fbGETSYSTEMTIME` | `GETSYSTEMTIME` | Beckhoff FB |
| `s_tFileTime` | `T_FileTime` |  |
| `s_nTaskIndex` | `BYTE` |  |
| `s_fbFlashPulse500mHz` | [FB_FlashPulse](FB_FlashPulse-%28POU%29-GSBF_Common) |  |
| `s_fbFlashPulse1Hz` | [FB_FlashPulse](FB_FlashPulse-%28POU%29-GSBF_Common) |  |
| `s_fbFlashPulse2Hz` | [FB_FlashPulse](FB_FlashPulse-%28POU%29-GSBF_Common) |  |
| `s_fbFlashPulse4Hz` | [FB_FlashPulse](FB_FlashPulse-%28POU%29-GSBF_Common) |  |
| `s_wLastMinute` | `WORD` |  |
| `s_nSecondsSinceStart` | `UDINT` | System time |
| `s_tmTaskCycleTime` | `TIME` |  |
| `s_dtLocalSystemTime` | `DT` |  |
| `s_stLocalTime` | `TIMESTRUCT` | year/month/day/hour/minute/second/ms |
| `s_sLocalDateYYYYMMDD` | `STRING` |  |
| `s_sLocalTimeHHMMSS` | `STRING` |  |
| `s_sHmiFormatDateTime` | `STRING` |  |
| `s_bPulse500mHz` | `BOOL` | Flash pulse at 0.5 Hz |
| `s_bPulse1Hz` | `BOOL` | Flash pulse at 1 Hz |
| `s_bPulse2Hz` | `BOOL` | Flash pulse at 2 Hz |
| `s_bPulse4Hz` | `BOOL` | Flash pulse at 4 Hz |
| `s_bOsrMinute` | `BOOL` | Trigger one-shot at 1 Minute |
| `s_bOsr500mHz` | `BOOL` | Trigger one-shot at 0.5 Hz |
| `s_bOsr1Hz` | `BOOL` | Trigger one-shot at 1 Hz |
| `s_bOsr2Hz` | `BOOL` | Trigger one-shot at 2 Hz |
| `s_bOsr4Hz` | `BOOL` | Trigger one-shot at 4 Hz |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_anEcMasterCfgSlaveCount` | `ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF UINT` | FB_System | Property to get number of configured slaves for the EtherCAT Masters. |
| `p_anEcMasterDeviceId` | `ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF UINT` | FB_System | Property to get device ID's of the EtherCAT Masters. |
| `p_asEcMasterAmsNetId` | `ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF T_AmsNetId` | FB_System | Property to get AMS net ID's of the EtherCAT Masters. |
| `p_bPulse1Hz` | `BOOL` | FB_System | Property to get s_bPulse1Hz (Flash pulse at 1 Hz). |
| `p_bPulse2Hz` | `BOOL` | FB_System | Property to get s_bPulse2Hz (Flash pulse at 2 Hz). |
| `p_bPulse4Hz` | `BOOL` | FB_System | Property to get s_bPulse4Hz (Flash pulse at 4 Hz). |
| `p_bPulse500mHz` | `BOOL` | FB_System | Property to get s_bPulse500mHz (Flash pulse at 0.5 Hz). |
| `p_bTriggerOsr1Hz` | `BOOL` | FB_System | Property to get s_bOsr1Hz (Trigger one-shot at 1 Hz). |
| `p_bTriggerOsr2Hz` | `BOOL` | FB_System | Property to get s_bOsr2Hz (Trigger one-shot at 2 Hz). |
| `p_bTriggerOsr4Hz` | `BOOL` | FB_System | Property to get s_bOsr4Hz (Trigger one-shot at 4 Hz). |
| `p_bTriggerOsr500mHz` | `BOOL` | FB_System | Property to get s_bOsr500mHz (Trigger one-shot at 0.5 Hz). |
| `p_bTriggerOsrMinute` | `BOOL` | FB_System | Property to get s_bOsrMinute(Trigger One-Shot at one minute). |
| `p_dtLocalSystemTime` | `DT` | FB_System | Property to get s_dtLocalSystemTime. |
| `p_sHmiFormatDateTime` | `STRING` | FB_System | Property to get s_sHmiFormatDateTime. |
| `p_sLocalDateYYYYMMDD` | `STRING` | FB_System | Property to get local date (YYYYMMDD). |
| `p_sLocalTimeHHMMSS` | `STRING` | FB_System | Property to get local time (HHMMSS). |
| `p_stLocalTime` | `TIMESTRUCT` | FB_System | Property to get local time (year/month/day/hour/minute/second/ms). |
| `p_tmTaskCycleTime` | `TIME` | FB_System | Property to get the task cycle time. |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
