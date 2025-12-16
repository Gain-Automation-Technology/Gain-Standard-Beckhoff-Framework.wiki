
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/System/FB_System.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/System/FB_System.TcPOU)


# FB_System (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

System variables such as xHz pulses, system times and dates for easy use throughout the project
No return value

## Class Diagram
```mermaid
classDiagram
    class FB_System {
        +p_anEcMasterCfgSlaveCount : ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF UINT
        +p_anEcMasterDeviceId : ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF UINT
        +p_asEcMasterAmsNetId : ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF T_AmsNetId
        +p_bPulse1Hz : BOOL
        +p_bPulse2Hz : BOOL
        +p_bPulse4Hz : BOOL
        +p_bPulse500mHz : BOOL
        +p_bTriggerOsr1Hz : BOOL
        +p_bTriggerOsr2Hz : BOOL
        +p_bTriggerOsr4Hz : BOOL
        +p_bTriggerOsr500mHz : BOOL
        +p_bTriggerOsrMinute : BOOL
        +p_dtLocalSystemTime : DT
        +p_sHmiFormatDateTime : STRING
        +p_sLocalDateYYYYMMDD : STRING
        +p_sLocalTimeHHMMSS : STRING
        +p_stLocalTime : TIMESTRUCT
        +p_tmTaskCycleTime : TIME
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main()
    }

    class FB_Base {
    }

    FB_System --|> FB_Base : extends
```










## 📋 Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_anEcMasterCfgSlaveCount` | `ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF UINT` |  | Property to get number of configured slaves for the EtherCAT Masters. |
| `p_anEcMasterDeviceId` | `ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF UINT` |  | Property to get device ID's of the EtherCAT Masters. |
| `p_asEcMasterAmsNetId` | `ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF T_AmsNetId` |  | Property to get AMS net ID's of the EtherCAT Masters. |
| `p_bPulse1Hz` | `BOOL` |  | Property to get s_bPulse1Hz (Flash pulse at 1 Hz). |
| `p_bPulse2Hz` | `BOOL` |  | Property to get s_bPulse2Hz (Flash pulse at 2 Hz). |
| `p_bPulse4Hz` | `BOOL` |  | Property to get s_bPulse4Hz (Flash pulse at 4 Hz). |
| `p_bPulse500mHz` | `BOOL` |  | Property to get s_bPulse500mHz (Flash pulse at 0.5 Hz). |
| `p_bTriggerOsr1Hz` | `BOOL` |  | Property to get s_bOsr1Hz (Trigger one-shot at 1 Hz). |
| `p_bTriggerOsr2Hz` | `BOOL` |  | Property to get s_bOsr2Hz (Trigger one-shot at 2 Hz). |
| `p_bTriggerOsr4Hz` | `BOOL` |  | Property to get s_bOsr4Hz (Trigger one-shot at 4 Hz). |
| `p_bTriggerOsr500mHz` | `BOOL` |  | Property to get s_bOsr500mHz (Trigger one-shot at 0.5 Hz). |
| `p_bTriggerOsrMinute` | `BOOL` |  | Property to get s_bOsrMinute(Trigger One-Shot at one minute). |
| `p_dtLocalSystemTime` | `DT` |  | Property to get s_dtLocalSystemTime. |
| `p_sHmiFormatDateTime` | `STRING` |  | Property to get s_sHmiFormatDateTime. |
| `p_sLocalDateYYYYMMDD` | `STRING` |  | Property to get local date (YYYYMMDD). |
| `p_sLocalTimeHHMMSS` | `STRING` |  | Property to get local time (HHMMSS). |
| `p_stLocalTime` | `TIMESTRUCT` |  | Property to get local time (year/month/day/hour/minute/second/ms). |
| `p_tmTaskCycleTime` | `TIME` |  | Property to get the task cycle time. |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## 🔧 Methods
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
