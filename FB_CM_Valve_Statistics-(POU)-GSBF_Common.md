
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Statistics/FB_CM_Valve_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Statistics/FB_CM_Valve_Statistics.TcPOU)


# FB_CM_Valve_Statistics (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_CM_Valve_Statistics {
        +p_tmMoveOffTime : TIME
        +p_tmMoveOnTime : TIME
        +p_nCntOff : ULINT [FB_CM_Valve_Base_Statistics]
        +p_nCntOn : ULINT [FB_CM_Valve_Base_Statistics]
        +p_nCntRelease : ULINT [FB_CM_Valve_Base_Statistics]
        +p_nCntFaults : ULINT [FB_CM_Base_Statistics]
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Reset()
        +m_SetMoveOffTime()
        +m_SetMoveOnTime()
        +m_IncOff() [FB_CM_Valve_Base_Statistics]
        +m_IncOn() [FB_CM_Valve_Base_Statistics]
        +m_IncRelease() [FB_CM_Valve_Base_Statistics]
        +m_IncCntFaults() [FB_CM_Base_Statistics]
        +m_Main() [FB_Base]
    }

    class FB_CM_Valve_Base_Statistics {
    }

    FB_CM_Valve_Statistics --|> FB_CM_Valve_Base_Statistics : extends

    class ITF_CM_Valve_Statistics {
        <<interface>>
    }

    FB_CM_Valve_Statistics ..|> ITF_CM_Valve_Statistics : implements
```












## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_tmMoveOffTime` | `TIME` |  | Time to reach OFF position (last movement). |
| `p_tmMoveOnTime` | `TIME` |  | Time to reach ON position (last movement). |
| `p_nCntOff` | `ULINT` | FB_CM_Valve_Base_Statistics | Number of off commands. |
| `p_nCntOn` | `ULINT` | FB_CM_Valve_Base_Statistics | Number of on commands. |
| `p_nCntRelease` | `ULINT` | FB_CM_Valve_Base_Statistics | Number of releases. |
| `p_nCntFaults` | `ULINT` | FB_CM_Base_Statistics | Get/Set configuration |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_Reset</strong></summary>

Auto-generated description for Reset.
</details>
<details>
<summary><strong>m_SetMoveOffTime</strong></summary>

Auto-generated description for SetMoveOffTime.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_tmTime` | `TIME` | INPUT | Time |
</details>
<details>
<summary><strong>m_SetMoveOnTime</strong></summary>

Auto-generated description for SetMoveOnTime.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_tmTime` | `TIME` | INPUT | Time |
</details>
<details>
<summary><strong>m_IncOff <em>(inherited from <a href="FB_CM_Valve_Base_Statistics-%28POU%29-GSBF_Common">FB_CM_Valve_Base_Statistics</a>)</em></strong></summary>

Auto-generated description for IncOff.
</details>
<details>
<summary><strong>m_IncOn <em>(inherited from <a href="FB_CM_Valve_Base_Statistics-%28POU%29-GSBF_Common">FB_CM_Valve_Base_Statistics</a>)</em></strong></summary>

Auto-generated description for IncOn.
</details>
<details>
<summary><strong>m_IncRelease <em>(inherited from <a href="FB_CM_Valve_Base_Statistics-%28POU%29-GSBF_Common">FB_CM_Valve_Base_Statistics</a>)</em></strong></summary>

Auto-generated description for IncRelease.
</details>
<details>
<summary><strong>m_IncCntFaults <em>(inherited from <a href="FB_CM_Base_Statistics-%28POU%29-GSBF_Common">FB_CM_Base_Statistics</a>)</em></strong></summary>

Auto-generated description for IncCntFaults.
</details>
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
