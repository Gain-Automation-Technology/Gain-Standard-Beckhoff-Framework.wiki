

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_System (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/System/FB_System.TcPOU](GBL/POUs/1_Management_Layer/System/FB_System.TcPOU)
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
    }

    class FB_Base {
    }

    FB_System --|> FB_Base : extends
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_System | m_Main | Method | Main method of the FB |
| FB_System | p_anEcMasterCfgSlaveCount | Property |  |
| FB_System | p_anEcMasterDeviceId | Property |  |
| FB_System | p_asEcMasterAmsNetId | Property |  |
| FB_System | p_bLicense_Valid | Property |  |
| FB_System | p_bPulse1Hz | Property |  |
| FB_System | p_bPulse2Hz | Property |  |
| FB_System | p_bPulse4Hz | Property |  |
| FB_System | p_bPulse500mHz | Property |  |
| FB_System | p_bTriggerOsr1Hz | Property |  |
| FB_System | p_bTriggerOsr2Hz | Property |  |
| FB_System | p_bTriggerOsr4Hz | Property |  |
| FB_System | p_bTriggerOsr500mHz | Property |  |
| FB_System | p_bTriggerOsrMinute | Property |  |
| FB_System | p_dtLocalSystemTime | Property |  |
| FB_System | p_sHmiFormatDateTime | Property |  |
| FB_System | p_sLocalDateYYYYMMDD | Property |  |
| FB_System | p_sLocalTimeHHMMSS | Property |  |
| FB_System | p_stLocalTime | Property |  |
| FB_System | p_tmLicense_TimeTillShutDown | Property |  |
| FB_System | p_tmTaskCycleTime | Property |  |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
