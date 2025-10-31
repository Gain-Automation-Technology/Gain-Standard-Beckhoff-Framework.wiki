
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_Base/_Statistics/FB_CM_MotorDol_Base_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_Base/_Statistics/FB_CM_MotorDol_Base_Statistics.TcPOU)

# FB_CM_MotorDol_Base_Statistics (FUNCTION_BLOCK)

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
        +s_nCntStartFwd : ULINT
        +s_nCntStartRev : ULINT
        +s_tmRunTimeFwd : LTIME
        +s_tmRunTimeRev : LTIME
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

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_AddRunTimeFwd | Method |  | FB_CM_MotorDol_Base_Statistics | Add run time fwd |
| m_AddRunTimeRev | Method |  | FB_CM_MotorDol_Base_Statistics | Add run time rev |
| m_IncCntFaults | Method |  | FB_CM_Base_Statistics | Inc cnt faults |
| m_IncStartFwd | Method |  | FB_CM_MotorDol_Base_Statistics | Inc start fwd |
| m_IncStartRev | Method |  | FB_CM_MotorDol_Base_Statistics | Inc start rev |
| m_Main | Method |  | FB_Base | Main method of the FB |
| m_Reset | Method |  | FB_CM_MotorDol_Base_Statistics | Reset state |
| p_nCntFaults | Property |  | FB_CM_Base_Statistics | Get/Set configuration |
| p_nCntStartFwd | Property | = &#39;call&#39;} | FB_CM_MotorDol_Base_Statistics |  |
| p_nCntStartRev | Property | = &#39;call&#39;} | FB_CM_MotorDol_Base_Statistics |  |
| p_sInstancePath | Property | = &#39;call&#39;} | FB_Base |  |
| p_tmRunTimeFwd | Property | = &#39;call&#39;} | FB_CM_MotorDol_Base_Statistics |  |
| p_tmRunTimeRev | Property | = &#39;call&#39;} | FB_CM_MotorDol_Base_Statistics |  |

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
