
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve_Base/_Statistics/FB_CM_Valve_Base_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve_Base/_Statistics/FB_CM_Valve_Base_Statistics.TcPOU)


# FB_CM_Valve_Base_Statistics (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_CM_Valve_Base_Statistics {
        +p_nCntOff : ULINT
        +p_nCntOn : ULINT
        +p_nCntRelease : ULINT
        +p_nCntFaults : ULINT [FB_CM_Base_Statistics]
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_IncOff()
        +m_IncOn()
        +m_IncRelease()
        +m_Reset()
        +m_IncCntFaults() [FB_CM_Base_Statistics]
        +m_Main() [FB_Base]
    }

    class FB_CM_Base_Statistics {
    }

    FB_CM_Valve_Base_Statistics --|> FB_CM_Base_Statistics : extends

    class ITF_CM_Valve_Base_Statistics {
        <<interface>>
    }

    FB_CM_Valve_Base_Statistics ..|> ITF_CM_Valve_Base_Statistics : implements
```










## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_nCntOff` | `ULINT` |  |  |
| `p_nCntOn` | `ULINT` |  |  |
| `p_nCntRelease` | `ULINT` |  |  |
| `p_nCntFaults` | `ULINT` | FB_CM_Base_Statistics | Get/Set configuration |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods
<details>
<summary><strong>m_IncOff</strong></summary>

Auto-generated description for IncOff.
</details>
<details>
<summary><strong>m_IncOn</strong></summary>

Auto-generated description for IncOn.
</details>
<details>
<summary><strong>m_IncRelease</strong></summary>

Auto-generated description for IncRelease.
</details>
<details>
<summary><strong>m_Reset</strong></summary>

Auto-generated description for Reset.
</details>
<details>
<summary><strong>m_IncCntFaults <em>(inherited from <a href="GSBF_Common/POUs/4_Control_Modules/Base/_Statistics/FB_CM_Base_Statistics">FB_CM_Base_Statistics</a>)</em></strong></summary>

Auto-generated description for IncCntFaults.
</details>
<details>
<summary><strong>m_Main <em>(inherited from <a href="GSBF_Common/POUs/5_Auxiliary/Base/FB_Base">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
