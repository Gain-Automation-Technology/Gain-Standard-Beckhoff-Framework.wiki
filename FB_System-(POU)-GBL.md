
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/System/FB_System.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/System/FB_System.TcPOU)

# FB_System (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_System {
        +m_Main()
        +p_anEcMasterCfgSlaveCount
        +p_anEcMasterDeviceId
        +p_asEcMasterAmsNetId
        +p_bLicense_Valid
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
        +p_tmLicense_TimeTillShutDown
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
| p_anEcMasterCfgSlaveCount | Property |  | FB_System | Property to get number of configured slaves for the EtherCAT Masters. |
| p_anEcMasterDeviceId | Property |  | FB_System | Property to get device ID&#39;s of the EtherCAT Masters. |
| p_asEcMasterAmsNetId | Property |  | FB_System | Property to get AMS net ID&#39;s of the EtherCAT Masters. |
| p_bLicense_Valid | Property |  | FB_System | GBL license state. The license is valid |
| p_bPulse1Hz | Property |  | FB_System | Property to get s_bPulse1Hz (Flash pulse at 1 Hz). |
| p_bPulse2Hz | Property |  | FB_System | Property to get s_bPulse2Hz (Flash pulse at 2 Hz). |
| p_bPulse4Hz | Property |  | FB_System | Property to get s_bPulse4Hz (Flash pulse at 4 Hz). |
| p_bPulse500mHz | Property |  | FB_System | Property to get s_bPulse500mHz (Flash pulse at 0.5 Hz). |
| p_bTriggerOsr1Hz | Property |  | FB_System | Property to get s_bOsr1Hz (Trigger one-shot at 1 Hz). |
| p_bTriggerOsr2Hz | Property |  | FB_System | Property to get s_bOsr2Hz (Trigger one-shot at 2 Hz). |
| p_bTriggerOsr4Hz | Property |  | FB_System | Property to get s_bOsr4Hz (Trigger one-shot at 4 Hz). |
| p_bTriggerOsr500mHz | Property |  | FB_System | Property to get s_bOsr500mHz (Trigger one-shot at 0.5 Hz). |
| p_bTriggerOsrMinute | Property |  | FB_System | Property to get s_bOsrMinute(Trigger One-Shot at one minute). |
| p_dtLocalSystemTime | Property |  | FB_System | Property to get s_dtLocalSystemTime. |
| p_sHmiFormatDateTime | Property |  | FB_System | Property to get s_sHmiFormatDateTime. |
| p_sInstancePath | Property | = &#39;call&#39;} | FB_Base |  |
| p_sLocalDateYYYYMMDD | Property |  | FB_System | Property to get local date (YYYYMMDD). |
| p_sLocalTimeHHMMSS | Property |  | FB_System | Property to get local time (HHMMSS). |
| p_stLocalTime | Property |  | FB_System | Property to get local time (year/month/day/hour/minute/second/ms). |
| p_tmLicense_TimeTillShutDown | Property |  | FB_System | GBL license state. When the license is invalid the this property show the remaining time until automatic stop of the CPU |
| p_tmTaskCycleTime | Property |  | FB_System | Property to get the task cycle time. |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
