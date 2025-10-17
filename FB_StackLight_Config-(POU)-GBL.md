
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_StackLight_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/StackLight/_Config/FB_StackLight_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/StackLight/_Config/FB_StackLight_Config.TcPOU)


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
### Interfaces/Implements

- Implements: `ITF_StackLight_Config`


## Methods

<details>
<summary><strong>m_Main <em>(inherited from FB_Base)</em></strong></summary>

Main method of the FB

</details>

