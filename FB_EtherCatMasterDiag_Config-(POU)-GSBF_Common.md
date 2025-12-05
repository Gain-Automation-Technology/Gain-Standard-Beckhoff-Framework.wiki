
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/_Config/FB_EtherCatMasterDiag_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/_Config/FB_EtherCatMasterDiag_Config.TcPOU)


# FB_EtherCatMasterDiag_Config (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_EtherCatMasterDiag_Config {
        +m_Main() : FB_Base
        +p_itfCfgAlmMasterEtherCat
        +p_itfCfgAlmSlaveEtherCat
        +p_sInstancePath : FB_Base
    }

    class FB_BaseExt_Config {
    }

    FB_EtherCatMasterDiag_Config --|> FB_BaseExt_Config : extends

    class ITF_FB_EtherCatMasterDiag_Config {
        <<interface>>
    }

    FB_EtherCatMasterDiag_Config ..|> ITF_FB_EtherCatMasterDiag_Config : implements
```
















## Properties
| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfCfgAlmMasterEtherCat` | `` | FB_EtherCatMasterDiag_Config | Get/Set configuration |
| `p_itfCfgAlmSlaveEtherCat` | `` | FB_EtherCatMasterDiag_Config | Get/Set configuration |
| `p_sInstancePath` | `` | FB_Base |  |

## Methods
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
