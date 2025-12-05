
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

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
        +m_IncMasterError()
        +m_IncSlaveError()
        +m_Reset()
        +m_Main() : FB_Base
        +p_nCntMasterError
        +p_nCntSlaveError
        +p_sInstancePath : FB_Base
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
| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_nCntMasterError` | `ULINT` | FB_EtherCatMasterDiag_Statistics | Gets the interface to the configuration |
| `p_nCntSlaveError` | `ULINT` | FB_EtherCatMasterDiag_Statistics | Gets the interface to the configuration |
| `p_sInstancePath` | `` | FB_Base |  |

## Methods
<details>
<summary><strong>m_IncMasterError</strong></summary>

Inc master error
</details>
<details>
<summary><strong>m_IncSlaveError</strong></summary>

Inc slave error
</details>
<details>
<summary><strong>m_Reset</strong></summary>

Reset state
</details>
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
