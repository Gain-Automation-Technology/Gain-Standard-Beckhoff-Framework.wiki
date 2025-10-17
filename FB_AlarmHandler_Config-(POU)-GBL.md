
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_AlarmHandler_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/FB_AlarmHandler_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/AlarmManagement/AlarmHandler/_DUTs/FB_AlarmHandler_Config.TcPOU)


## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

## Class Diagram

```mermaid
classDiagram
    class FB_AlarmHandler_Config {
        +m_Main() : FB_Base
        +p_bCfgAutoReset
        +p_bCfgEnable
        +p_eCfgSeverity
        +p_nCfgId
        +p_stCfgEventEntry
        +p_tmCfgDelay
        +p_sInstancePath : FB_Base
    }

    class FB_Base {
    }

    FB_AlarmHandler_Config --|> FB_Base : extends

    class ITF_AlarmHandler_Config {
        <<interface>>
    }

    FB_AlarmHandler_Config ..|> ITF_AlarmHandler_Config : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_AlarmHandler_Config | p_bCfgAutoReset | Property |  |
| FB_AlarmHandler_Config | p_bCfgEnable | Property |  |
| FB_AlarmHandler_Config | p_eCfgSeverity | Property |  |
| FB_AlarmHandler_Config | p_nCfgId | Property |  |
| FB_AlarmHandler_Config | p_stCfgEventEntry | Property |  |
| FB_AlarmHandler_Config | p_tmCfgDelay | Property |  |
| FB_Base | m_Main | Method | Main method of the FB |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_AlarmHandler_Config`


## Methods

<details>
<summary><strong>m_Main <em>(inherited from FB_Base)</em></strong></summary>

Main method of the FB

</details>

