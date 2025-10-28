

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_AnalogOutput_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/AnalogOutput/_Config/FB_AnalogOutput_Config.TcPOU](GBL/POUs/5_Auxiliary/IO/AnalogOutput/_Config/FB_AnalogOutput_Config.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

## Class Diagram

```mermaid
classDiagram
    class FB_AnalogOutput_Config {
        +m_Main() : FB_Base
        +p_bLimitValToMinMax : FB_Analog_Config
        +p_fInMax : FB_Analog_Config
        +p_fInMin : FB_Analog_Config
        +p_fOutMax : FB_Analog_Config
        +p_fOutMin : FB_Analog_Config
        +p_sInstancePath : FB_Base
    }

    class FB_Analog_Config {
    }

    FB_AnalogOutput_Config --|> FB_Analog_Config : extends

    class ITF_AnalogOutput_config {
        <<interface>>
    }

    FB_AnalogOutput_Config ..|> ITF_AnalogOutput_config : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_Base | m_Main | Method | Main method of the FB |
| FB_Analog_Config | p_bLimitValToMinMax | Property |  |
| FB_Analog_Config | p_fInMax | Property |  |
| FB_Analog_Config | p_fInMin | Property |  |
| FB_Analog_Config | p_fOutMax | Property |  |
| FB_Analog_Config | p_fOutMin | Property |  |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_Analog_Config](FB_Analog_Config-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Main <em>(inherited from FB_Base)</em></strong></summary>

Main method of the FB
</details>
