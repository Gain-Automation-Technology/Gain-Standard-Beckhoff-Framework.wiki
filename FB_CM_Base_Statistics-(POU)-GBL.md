
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Base/_Statistics/FB_CM_Base_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Base/_Statistics/FB_CM_Base_Statistics.TcPOU)

# FB_CM_Base_Statistics (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_CM_Base_Statistics {
        +m_IncCntFaults()
        +m_Reset()
        +m_Main() : FB_Base
        +p_nCntFaults
        +p_sInstancePath : FB_Base
        +s_nCntFaults : ULINT
    }

    class FB_BaseExt_Statistics {
    }

    FB_CM_Base_Statistics --|> FB_BaseExt_Statistics : extends

    class ITF_CM_Base_Statistics {
        <<interface>>
    }

    FB_CM_Base_Statistics ..|> ITF_CM_Base_Statistics : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_IncCntFaults | Method |  | FB_CM_Base_Statistics | Inc cnt faults |
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GBL) | Main method of the FB |
| m_Reset | Method |  | FB_CM_Base_Statistics | Reset state |
| p_nCntFaults | Property | ULINT | FB_CM_Base_Statistics | Get/Set configuration |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt_Statistics](FB_BaseExt_Statistics-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_IncCntFaults</strong></summary>

Inc cnt faults
</details>
<details>
<summary><strong>m_Reset</strong></summary>

Reset state
</details>
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GBL">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
