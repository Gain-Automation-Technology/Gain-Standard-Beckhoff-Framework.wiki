# FB_System (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/System/FB_System.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/System/FB_System.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_System {
        +m_Main()
        +m_AddHmi(): BOOL
        +p_anEcMasterCfgSlaveCount
        +p_anEcMasterDeviceId
        +p_asEcMasterAmsNetId
    }

    class FB_Base {
    }

    FB_System --|> FB_Base : extends
```

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: —


## 🔗 Related Components

This component uses the following components:

- `FB_FlashPulse`

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_nIndex` |`INT`| `` |  |
| `s_fbCurTaskIndex` |`GETCURTASKINDEX`| `` | Beckhoff FB |
| `s_fbGETSYSTEMTIME` |`GETSYSTEMTIME`| `` | Beckhoff FB |
| `s_tFileTime` |`T_FileTime`| `` |  |
| `s_nTaskIndex` |`BYTE`| `` |  |
| `s_fbFlashPulse500mHz` |`FB_FlashPulse`| `` |  |
| `s_fbFlashPulse1Hz` |`FB_FlashPulse`| `` |  |
| `s_fbFlashPulse2Hz` |`FB_FlashPulse`| `` |  |
| `s_fbFlashPulse4Hz` |`FB_FlashPulse`| `` |  |
| `s_wLastMinute` |`WORD`| `` |  |
| `s_fbEthercatMasterInfo` |`ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF FB_EthercatMasterInfo`| `` | EtherCAT Master Diagnosis |
| `s_nSecondsSinceStart` |`UDINT`| `` | System time |
| `s_tmTaskCycleTime` |`TIME`| `` |  |
| `s_dtLocalSystemTime` |`DT`| `` |  |
| `s_stLocalTime` |`TIMESTRUCT`| `` | year/month/day/hour/minute/second/ms |
| `s_sLocalDateYYYYMMDD` |`STRING`| `` |  |
| `s_sLocalTimeHHMMSS` |`STRING`| `` |  |
| `s_sHmiFormatDateTime` |`STRING`| `` |  |
| `s_bPulse500mHz` |`BOOL`| `` | Flash pulse at 0.5 Hz |
| `s_bPulse1Hz` |`BOOL`| `` | Flash pulse at 1 Hz |
| `s_bPulse2Hz` |`BOOL`| `` | Flash pulse at 2 Hz |
| `s_bPulse4Hz` |`BOOL`| `` | Flash pulse at 4 Hz |
| `s_bOsrMinute` |`BOOL`| `` | Trigger one-shot at 1 Minute |
| `s_bOsr500mHz` |`BOOL`| `` | Trigger one-shot at 0.5 Hz |
| `s_bOsr1Hz` |`BOOL`| `` | Trigger one-shot at 1 Hz |
| `s_bOsr2Hz` |`BOOL`| `` | Trigger one-shot at 2 Hz |
| `s_bOsr4Hz` |`BOOL`| `` | Trigger one-shot at 4 Hz |


## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB

</details>

## Properties

<details>
<summary><strong>p_anEcMasterCfgSlaveCount</strong></summary>

```st
PROPERTY p_anEcMasterCfgSlaveCount
```

</details>

<details>
<summary><strong>p_anEcMasterDeviceId</strong></summary>

```st
PROPERTY p_anEcMasterDeviceId
```

</details>

<details>
<summary><strong>p_asEcMasterAmsNetId</strong></summary>

```st
PROPERTY p_asEcMasterAmsNetId
```

</details>

<details>
<summary><strong>p_bLicense_Valid</strong></summary>

```st
PROPERTY p_bLicense_Valid
```

</details>

<details>
<summary><strong>p_bPulse1Hz</strong></summary>

```st
PROPERTY p_bPulse1Hz
```

</details>

<details>
<summary><strong>p_bPulse2Hz</strong></summary>

```st
PROPERTY p_bPulse2Hz
```

</details>

<details>
<summary><strong>p_bPulse4Hz</strong></summary>

```st
PROPERTY p_bPulse4Hz
```

</details>

<details>
<summary><strong>p_bPulse500mHz</strong></summary>

```st
PROPERTY p_bPulse500mHz
```

</details>

<details>
<summary><strong>p_bTriggerOsr1Hz</strong></summary>

```st
PROPERTY p_bTriggerOsr1Hz
```

</details>

<details>
<summary><strong>p_bTriggerOsr2Hz</strong></summary>

```st
PROPERTY p_bTriggerOsr2Hz
```

</details>

<details>
<summary><strong>p_bTriggerOsr4Hz</strong></summary>

```st
PROPERTY p_bTriggerOsr4Hz
```

</details>

<details>
<summary><strong>p_bTriggerOsr500mHz</strong></summary>

```st
PROPERTY p_bTriggerOsr500mHz
```

</details>

<details>
<summary><strong>p_bTriggerOsrMinute</strong></summary>

```st
PROPERTY p_bTriggerOsrMinute
```

</details>

<details>
<summary><strong>p_dtLocalSystemTime</strong></summary>

```st
PROPERTY p_dtLocalSystemTime
```

</details>

<details>
<summary><strong>p_sHmiFormatDateTime</strong></summary>

```st
PROPERTY p_sHmiFormatDateTime
```

</details>

<details>
<summary><strong>p_sLocalDateYYYYMMDD</strong></summary>

```st
PROPERTY p_sLocalDateYYYYMMDD
```

</details>

<details>
<summary><strong>p_sLocalTimeHHMMSS</strong></summary>

```st
PROPERTY p_sLocalTimeHHMMSS
```

</details>

<details>
<summary><strong>p_stLocalTime</strong></summary>

```st
PROPERTY p_stLocalTime
```

</details>

<details>
<summary><strong>p_tmLicense_TimeTillShutDown</strong></summary>

```st
PROPERTY p_tmLicense_TimeTillShutDown
```

</details>

<details>
<summary><strong>p_tmTaskCycleTime</strong></summary>

```st
PROPERTY p_tmTaskCycleTime
```

</details>

