
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/DigitalInput/_Config/FB_DigitalInput_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/DigitalInput/_Config/FB_DigitalInput_Config.TcPOU)

# FB_DigitalInput_Config (FUNCTION_BLOCK)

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
        +s_bCfgInvert : BOOL
        +s_tmOnDelay : TIME
        +s_tmOffDelay : TIME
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

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GBL) | Main method of the FB |
| p_bCfgInvert | Property | Bool | FB_DigitalInput_Config | Get/Set configuration |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |
| p_tmOffDelay | Property | TIME | FB_DigitalInput_Config | Get/Set configuration |
| p_tmOnDelay | Property | TIME | FB_DigitalInput_Config | Get/Set configuration |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt_Config](FB_BaseExt_Config-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GBL">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
