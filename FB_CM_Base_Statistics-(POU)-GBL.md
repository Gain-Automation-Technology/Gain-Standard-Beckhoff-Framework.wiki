
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_CM_Base_Statistics (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Base/_Statistics/FB_CM_Base_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Base/_Statistics/FB_CM_Base_Statistics.TcPOU)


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

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_CM_Base_Statistics | m_IncCntFaults | Method | Inc cnt faults |
| FB_CM_Base_Statistics | m_Reset | Method | Reset state |
| FB_CM_Base_Statistics | p_nCntFaults | Property |  |
| FB_Base | m_Main | Method | Main method of the FB |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt_Statistics](FB_BaseExt_Statistics-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_CM_Base_Statistics`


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
<summary><strong>m_Main <em>(inherited from FB_Base)</em></strong></summary>

Main method of the FB

</details>

