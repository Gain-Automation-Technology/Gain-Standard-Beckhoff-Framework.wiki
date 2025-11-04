
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Base/_Config/FB_CM_Base_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Base/_Config/FB_CM_Base_Config.TcPOU)

# FB_CM_Base_Config (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_Base_Config {
        +m_Main() : FB_Base
        +p_bCfgEnable
        +p_stCfgEventEntry
        +p_sInstancePath : FB_Base
        +s_bCfgEnable : BOOL
        +s_stCfgEventEntry : TcEventEntry
    }

    class FB_BaseExt_Config {
    }

    FB_CM_Base_Config --|> FB_BaseExt_Config : extends

    class ITF_CM_Base_Config {
        <<interface>>
    }

    FB_CM_Base_Config ..|> ITF_CM_Base_Config : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GBL) | Main method of the FB |
| p_bCfgEnable | Property | BOOL | FB_CM_Base_Config | Get/Set configuration |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |
| p_stCfgEventEntry | Property | TcEventEntry | FB_CM_Base_Config | Optional. Event entry |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt_Config](FB_BaseExt_Config-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GBL">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
