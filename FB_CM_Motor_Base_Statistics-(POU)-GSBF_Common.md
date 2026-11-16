
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/_Statistics/FB_CM_Motor_Base_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/_Statistics/FB_CM_Motor_Base_Statistics.TcPOU)


# FB_CM_Motor_Base_Statistics (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_CM_Motor_Base_Statistics {
        +p_nCntStartFwd : ULINT
        +p_nCntStartRev : ULINT
        +p_tmRunTimeFwd : LTIME
        +p_tmRunTimeRev : LTIME
        +p_nCntFaults : ULINT [FB_CM_Base_Statistics]
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_AddRunTimeFwd()
        +m_AddRunTimeRev()
        +m_IncStartFwd()
        +m_IncStartRev()
        +m_Reset()
        +m_IncCntFaults() [FB_CM_Base_Statistics]
        +m_Main() [FB_Base]
    }

    class FB_CM_Base_Statistics {
    }

    FB_CM_Motor_Base_Statistics --|> FB_CM_Base_Statistics : extends

    class ITF_CM_Motor_Base_Statistics {
        <<interface>>
    }

    FB_CM_Motor_Base_Statistics ..|> ITF_CM_Motor_Base_Statistics : implements
```












## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_nCntStartFwd` | `ULINT` |  | Number of forward starts. |
| `p_nCntStartRev` | `ULINT` |  | Number of reverse starts. |
| `p_tmRunTimeFwd` | `LTIME` |  | Total run time forward. |
| `p_tmRunTimeRev` | `LTIME` |  | Total run time reverse. |
| `p_nCntFaults` | `ULINT` | FB_CM_Base_Statistics | Get/Set configuration |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_AddRunTimeFwd</strong></summary>

Auto-generated description for AddRunTimeFwd.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_tmTime` | `LTIME` | INPUT | Time |
</details>
<details>
<summary><strong>m_AddRunTimeRev</strong></summary>

Auto-generated description for AddRunTimeRev.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_tmTime` | `LTIME` | INPUT | Time |
</details>
<details>
<summary><strong>m_IncStartFwd</strong></summary>

Auto-generated description for IncStartFwd.
</details>
<details>
<summary><strong>m_IncStartRev</strong></summary>

Auto-generated description for IncStartRev.
</details>
<details>
<summary><strong>m_Reset</strong></summary>

Auto-generated description for Reset.
</details>
<details>
<summary><strong>m_IncCntFaults <em>(inherited from <a href="FB_CM_Base_Statistics-%28POU%29-GSBF_Common">FB_CM_Base_Statistics</a>)</em></strong></summary>

Auto-generated description for IncCntFaults.
</details>
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
