
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/FB_CM_MotorVFD_Lenze_i5xx_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/FB_CM_MotorVFD_Lenze_i5xx_Statistics.TcPOU)

# FB_CM_MotorVFD_Lenze_i5xx_Statistics (FUNCTION_BLOCK)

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

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_IncCntFaults | Method |  | [FB_CM_Base_Statistics](FB_CM_Base_Statistics-%28POU%29-GBL) | Inc cnt faults |
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GBL) | Main method of the FB |
| m_Reset | Method |  | [FB_CM_Base_Statistics](FB_CM_Base_Statistics-%28POU%29-GBL) | Reset state |
| p_nCntFaults | Property | ULINT | [FB_CM_Base_Statistics](FB_CM_Base_Statistics-%28POU%29-GBL) | Get/Set configuration |
| p_nCntStartFwd | Property | ULINT | [FB_CM_MotorVFD_Base_Statistics](FB_CM_MotorVFD_Base_Statistics-%28POU%29-GBL) |  |
| p_nCntStartRev | Property | ULINT | [FB_CM_MotorVFD_Base_Statistics](FB_CM_MotorVFD_Base_Statistics-%28POU%29-GBL) |  |
| p_nCntStop | Property | ULINT | [FB_CM_MotorVFD_Base_Statistics](FB_CM_MotorVFD_Base_Statistics-%28POU%29-GBL) |  |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_MotorVFD_Base_Statistics](FB_CM_MotorVFD_Base_Statistics-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_IncCntFaults <em>(inherited from <a href="FB_CM_Base_Statistics-%28POU%29-GBL">FB_CM_Base_Statistics</a>)</em></strong></summary>

Inc cnt faults
</details>
<details>
<summary><strong>m_Reset <em>(inherited from <a href="FB_CM_Base_Statistics-%28POU%29-GBL">FB_CM_Base_Statistics</a>)</em></strong></summary>

Reset state
</details>
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GBL">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
