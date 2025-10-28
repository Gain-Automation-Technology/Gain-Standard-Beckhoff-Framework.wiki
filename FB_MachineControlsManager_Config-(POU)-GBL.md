

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_MachineControlsManager_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/MachineControlsManagement/_Config/FB_MachineControlsManager_Config.TcPOU](GBL/POUs/1_Management_Layer/MachineControlsManagement/_Config/FB_MachineControlsManager_Config.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

## Class Diagram

```mermaid
classDiagram
    class FB_MachineControlsManager_Config {
        +m_Main() : FB_Base
        +p_aItfDiBtnStart
        +p_aItfDiBtnStop
        +p_itfDoStartButtonLight
        +p_itfDoStopButtonLight
        +p_itfStackLight
        +p_tmStartButtonLight_FlashTime
        +p_sInstancePath : FB_Base
    }

    class FB_BaseExt_Config {
    }

    FB_MachineControlsManager_Config --|> FB_BaseExt_Config : extends

    class ITF_MachineControlsManager_Config {
        <<interface>>
    }

    FB_MachineControlsManager_Config ..|> ITF_MachineControlsManager_Config : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_MachineControlsManager_Config | p_aItfDiBtnStart | Property |  |
| FB_MachineControlsManager_Config | p_aItfDiBtnStop | Property |  |
| FB_MachineControlsManager_Config | p_itfDoStartButtonLight | Property |  |
| FB_MachineControlsManager_Config | p_itfDoStopButtonLight | Property |  |
| FB_MachineControlsManager_Config | p_itfStackLight | Property |  |
| FB_MachineControlsManager_Config | p_tmStartButtonLight_FlashTime | Property |  |
| FB_Base | m_Main | Method | Main method of the FB |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt_Config](FB_BaseExt_Config-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Main <em>(inherited from FB_Base)</em></strong></summary>

Main method of the FB
</details>
