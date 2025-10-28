

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_CM_MotorDol_Base_Statistics (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_Base/_Statistics/FB_CM_MotorDol_Base_Statistics.TcPOU](GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_Base/_Statistics/FB_CM_MotorDol_Base_Statistics.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_CM_MotorDol_Base_Statistics {
        +m_AddRunTimeFwd()
        +m_AddRunTimeRev()
        +m_IncStartFwd()
        +m_IncStartRev()
        +m_Reset()
        +m_IncCntFaults() : FB_CM_Base_Statistics
        +m_Main() : FB_Base
        +p_nCntStartFwd
        +p_nCntStartRev
        +p_tmRunTimeFwd
        +p_tmRunTimeRev
        +p_nCntFaults : FB_CM_Base_Statistics
        +p_sInstancePath : FB_Base
    }

    class FB_CM_Base_Statistics {
    }

    FB_CM_MotorDol_Base_Statistics --|> FB_CM_Base_Statistics : extends

    class ITF_CM_MotorDol_Base_Statistics {
        <<interface>>
    }

    FB_CM_MotorDol_Base_Statistics ..|> ITF_CM_MotorDol_Base_Statistics : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_CM_MotorDol_Base_Statistics | m_AddRunTimeFwd | Method | Add run time fwd |
| FB_CM_MotorDol_Base_Statistics | m_AddRunTimeRev | Method | Add run time rev |
| FB_CM_MotorDol_Base_Statistics | m_IncStartFwd | Method | Inc start fwd |
| FB_CM_MotorDol_Base_Statistics | m_IncStartRev | Method | Inc start rev |
| FB_CM_MotorDol_Base_Statistics | m_Reset | Method | Reset state |
| FB_CM_MotorDol_Base_Statistics | p_nCntStartFwd | Property |  |
| FB_CM_MotorDol_Base_Statistics | p_nCntStartRev | Property |  |
| FB_CM_MotorDol_Base_Statistics | p_tmRunTimeFwd | Property |  |
| FB_CM_MotorDol_Base_Statistics | p_tmRunTimeRev | Property |  |
| FB_CM_Base_Statistics | m_IncCntFaults | Method | Inc cnt faults |
| FB_Base | m_Main | Method | Main method of the FB |
| FB_CM_Base_Statistics | p_nCntFaults | Property |  |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_CM_Base_Statistics](FB_CM_Base_Statistics-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_AddRunTimeFwd</strong></summary>

Add run time fwd
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_tmTime` | `LTIME` | INPUT |  |
</details>
<details>
<summary><strong>m_AddRunTimeRev</strong></summary>

Add run time rev
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_tmTime` | `LTIME` | INPUT |  |
</details>
<details>
<summary><strong>m_IncStartFwd</strong></summary>

Inc start fwd
</details>
<details>
<summary><strong>m_IncStartRev</strong></summary>

Inc start rev
</details>
<details>
<summary><strong>m_Reset</strong></summary>

Reset state
</details>
<details>
<summary><strong>m_IncCntFaults <em>(inherited from FB_CM_Base_Statistics)</em></strong></summary>

Inc cnt faults
</details>
<details>
<summary><strong>m_Main <em>(inherited from FB_Base)</em></strong></summary>

Main method of the FB
</details>
