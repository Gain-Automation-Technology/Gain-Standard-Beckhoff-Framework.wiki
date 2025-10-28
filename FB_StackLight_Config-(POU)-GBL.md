

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_StackLight_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/StackLight/_Config/FB_StackLight_Config.TcPOU](GBL/POUs/5_Auxiliary/StackLight/_Config/FB_StackLight_Config.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

## Class Diagram

```mermaid
classDiagram
    class FB_StackLight_Config {
        +m_Main() : FB_Base
        +p_itfDoHorn
        +p_itfDoStackLight_Blue
        +p_itfDoStackLight_Green
        +p_itfDoStackLight_Orange
        +p_itfDoStackLight_Red
        +p_itfDoStackLight_White
        +p_tmStackLight_FlashTime
        +p_sInstancePath : FB_Base
    }

    class FB_BaseExt_Config {
    }

    FB_StackLight_Config --|> FB_BaseExt_Config : extends

    class ITF_StackLight_Config {
        <<interface>>
    }

    FB_StackLight_Config ..|> ITF_StackLight_Config : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_StackLight_Config | p_itfDoHorn | Property |  |
| FB_StackLight_Config | p_itfDoStackLight_Blue | Property |  |
| FB_StackLight_Config | p_itfDoStackLight_Green | Property |  |
| FB_StackLight_Config | p_itfDoStackLight_Orange | Property |  |
| FB_StackLight_Config | p_itfDoStackLight_Red | Property |  |
| FB_StackLight_Config | p_itfDoStackLight_White | Property |  |
| FB_StackLight_Config | p_tmStackLight_FlashTime | Property |  |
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
