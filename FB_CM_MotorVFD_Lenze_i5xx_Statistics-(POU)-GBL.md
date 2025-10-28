

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_CM_MotorVFD_Lenze_i5xx_Statistics (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/FB_CM_MotorVFD_Lenze_i5xx_Statistics.TcPOU](GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/FB_CM_MotorVFD_Lenze_i5xx_Statistics.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

## Class Diagram

```mermaid
classDiagram
    class FB_CM_MotorVFD_Lenze_i5xx_Statistics {
        +m_IncCntFaults() : FB_CM_Base_Statistics
        +m_Reset() : FB_CM_Base_Statistics
        +m_Main() : FB_Base
        +p_nCntStartFwd : FB_CM_MotorVFD_Base_Statistics
        +p_nCntStartRev : FB_CM_MotorVFD_Base_Statistics
        +p_nCntStop : FB_CM_MotorVFD_Base_Statistics
        +p_nCntFaults : FB_CM_Base_Statistics
        +p_sInstancePath : FB_Base
    }

    class FB_CM_MotorVFD_Base_Statistics {
    }

    FB_CM_MotorVFD_Lenze_i5xx_Statistics --|> FB_CM_MotorVFD_Base_Statistics : extends

    class ITF_CM_MotorVFD_Lenze_i5xx_Statistics {
        <<interface>>
    }

    FB_CM_MotorVFD_Lenze_i5xx_Statistics ..|> ITF_CM_MotorVFD_Lenze_i5xx_Statistics : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_CM_Base_Statistics | m_IncCntFaults | Method | Inc cnt faults |
| FB_CM_Base_Statistics | m_Reset | Method | Reset state |
| FB_Base | m_Main | Method | Main method of the FB |
| FB_CM_MotorVFD_Base_Statistics | p_nCntStartFwd | Property |  |
| FB_CM_MotorVFD_Base_Statistics | p_nCntStartRev | Property |  |
| FB_CM_MotorVFD_Base_Statistics | p_nCntStop | Property |  |
| FB_CM_Base_Statistics | p_nCntFaults | Property |  |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_MotorVFD_Base_Statistics](FB_CM_MotorVFD_Base_Statistics-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_IncCntFaults <em>(inherited from FB_CM_Base_Statistics)</em></strong></summary>

Inc cnt faults
</details>
<details>
<summary><strong>m_Reset <em>(inherited from FB_CM_Base_Statistics)</em></strong></summary>

Reset state
</details>
<details>
<summary><strong>m_Main <em>(inherited from FB_Base)</em></strong></summary>

Main method of the FB
</details>
