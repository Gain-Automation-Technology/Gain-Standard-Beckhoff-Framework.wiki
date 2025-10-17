
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_Light_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/Light/_Config/FB_Light_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/Light/_Config/FB_Light_Config.TcPOU)


## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

## Class Diagram

```mermaid
classDiagram
    class FB_Light_Config {
        +m_Main() : FB_Base
        +p_itfLight
        +p_tmCfgFlashTimeOff
        +p_tmCfgFlashTimeOn
        +p_sInstancePath : FB_Base
    }

    class FB_BaseExt_Config {
    }

    FB_Light_Config --|> FB_BaseExt_Config : extends

    class ITF_Light_Config {
        <<interface>>
    }

    FB_Light_Config ..|> ITF_Light_Config : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_Light_Config | p_itfLight | Property |  |
| FB_Light_Config | p_tmCfgFlashTimeOff | Property |  |
| FB_Light_Config | p_tmCfgFlashTimeOn | Property |  |
| FB_Base | m_Main | Method | Main method of the FB |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt_Config](FB_BaseExt_Config-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_Light_Config`


## Methods

<details>
<summary><strong>m_Main <em>(inherited from FB_Base)</em></strong></summary>

Main method of the FB

</details>

