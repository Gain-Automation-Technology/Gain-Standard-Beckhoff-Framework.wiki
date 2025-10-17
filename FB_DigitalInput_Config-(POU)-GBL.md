
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_DigitalInput_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/DigitalInput/_Config/FB_DigitalInput_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/DigitalInput/_Config/FB_DigitalInput_Config.TcPOU)


## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

## Class Diagram

```mermaid
classDiagram
    class FB_DigitalInput_Config {
        +m_Main() : FB_Base
        +p_bCfgInvert
        +p_tmOffDelay
        +p_tmOnDelay
        +p_sInstancePath : FB_Base
    }

    class FB_BaseExt_Config {
    }

    FB_DigitalInput_Config --|> FB_BaseExt_Config : extends

    class ITF_DigitalInput_Config {
        <<interface>>
    }

    FB_DigitalInput_Config ..|> ITF_DigitalInput_Config : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_DigitalInput_Config | p_bCfgInvert | Property |  |
| FB_DigitalInput_Config | p_tmOffDelay | Property |  |
| FB_DigitalInput_Config | p_tmOnDelay | Property |  |
| FB_Base | m_Main | Method | Main method of the FB |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt_Config](FB_BaseExt_Config-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_DigitalInput_Config`


## Methods

<details>
<summary><strong>m_Main <em>(inherited from FB_Base)</em></strong></summary>

Main method of the FB

</details>

