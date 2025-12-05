
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/_Alarms/FB_EtherCatMasterDiag_Alarms.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/_Alarms/FB_EtherCatMasterDiag_Alarms.TcPOU)


# FB_EtherCatMasterDiag_Alarms (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_EtherCatMasterDiag_Alarms {
        +m_Main() : FB_Base
        +p_itfAlmMasterEtherCat
        +p_itfAlmSlaveEtherCat
        +p_sInstancePath : FB_Base
    }

    class FB_BaseExt {
    }

    FB_EtherCatMasterDiag_Alarms --|> FB_BaseExt : extends

    class ITF_FB_EtherCatMasterDiag_Alarms {
        <<interface>>
    }

    FB_EtherCatMasterDiag_Alarms ..|> ITF_FB_EtherCatMasterDiag_Alarms : implements
```
















## Properties
| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfAlmMasterEtherCat` | `` | FB_EtherCatMasterDiag_Alarms | Get Alarm |
| `p_itfAlmSlaveEtherCat` | `` | FB_EtherCatMasterDiag_Alarms | Get Alarm |
| `p_sInstancePath` | `` | FB_Base |  |

## Methods
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
