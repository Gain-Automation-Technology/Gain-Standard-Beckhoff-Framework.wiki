
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_DigitalOutput_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/DigitalOutput/_Config/FB_DigitalOutput_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/DigitalOutput/_Config/FB_DigitalOutput_Config.TcPOU)


## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

## Class Diagram

```mermaid
classDiagram
    class FB_DigitalOutput_Config {
        +m_Main() : FB_Base
        +p_bCfgInvert
        +p_sInstancePath : FB_Base
    }

    class FB_Base {
    }

    FB_DigitalOutput_Config --|> FB_Base : extends

    class ITF_DigitalOutput_Config {
        <<interface>>
    }

    FB_DigitalOutput_Config ..|> ITF_DigitalOutput_Config : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_DigitalOutput_Config | p_bCfgInvert | Property |  |
| FB_Base | m_Main | Method | Main method of the FB |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Base](FB_Base-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_DigitalOutput_Config`


## Methods

<details>
<summary><strong>m_Main <em>(inherited from FB_Base)</em></strong></summary>

Main method of the FB

</details>

