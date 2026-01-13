
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/_Statistics/FB_EtherCatMasterDiag_Statistics.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/_Statistics/FB_EtherCatMasterDiag_Statistics.TcPOU)


# FB_EtherCatMasterDiag_Statistics (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_EtherCatMasterDiag_Statistics {
        +p_nCntMasterError : ULINT
        +p_nCntSlaveError : ULINT
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_IncMasterError()
        +m_IncSlaveError()
        +m_Reset()
        +m_Main() [FB_Base]
    }

    class FB_BaseExt_Statistics {
    }

    FB_EtherCatMasterDiag_Statistics --|> FB_BaseExt_Statistics : extends

    class ITF_FB_EtherCatMasterDiag_Statistics {
        <<interface>>
    }

    FB_EtherCatMasterDiag_Statistics ..|> ITF_FB_EtherCatMasterDiag_Statistics : implements
```












## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_nCntMasterError` | `ULINT` |  | Gets the interface to the configuration |
| `p_nCntSlaveError` | `ULINT` |  | Gets the interface to the configuration |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_IncMasterError</strong></summary>

Auto-generated description for IncMasterError.
</details>
<details>
<summary><strong>m_IncSlaveError</strong></summary>

Auto-generated description for IncSlaveError.
</details>
<details>
<summary><strong>m_Reset</strong></summary>

Auto-generated description for Reset.
</details>
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
