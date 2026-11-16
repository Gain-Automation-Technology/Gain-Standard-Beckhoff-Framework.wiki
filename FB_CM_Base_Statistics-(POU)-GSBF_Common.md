
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Base/_Statistics/FB_CM_Base_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Base/_Statistics/FB_CM_Base_Statistics.TcPOU)


# FB_CM_Base_Statistics (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_CM_Base_Statistics {
        +p_nCntFaults : ULINT
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_IncCntFaults()
        +m_Reset()
        +m_Main() [FB_Base]
    }

    class FB_BaseExt_Statistics {
    }

    FB_CM_Base_Statistics --|> FB_BaseExt_Statistics : extends

    class ITF_CM_Base_Statistics {
        <<interface>>
    }

    FB_CM_Base_Statistics ..|> ITF_CM_Base_Statistics : implements
```












## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_nCntFaults` | `ULINT` |  | Get/Set configuration |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_IncCntFaults</strong></summary>

Auto-generated description for IncCntFaults.
</details>
<details>
<summary><strong>m_Reset</strong></summary>

Auto-generated description for Reset.
</details>
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
