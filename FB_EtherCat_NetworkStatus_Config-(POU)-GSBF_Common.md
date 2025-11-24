
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_NetworkStatus/DUTs/FB_EtherCat_NetworkStatus_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_NetworkStatus/DUTs/FB_EtherCat_NetworkStatus_Config.TcPOU)


# FB_EtherCat_NetworkStatus_Config (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_EtherCat_NetworkStatus_Config {
        +p_aitfCfgAlmECatSlaveDiag
        +p_itfCfgAlmECatMaster
    }

    class ITF_EtherCat_NetworkStatus_Config {
        <<interface>>
    }

    FB_EtherCat_NetworkStatus_Config ..|> ITF_EtherCat_NetworkStatus_Config : implements
```










## Properties
| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_aitfCfgAlmECatSlaveDiag` | `ARRAY[0..3] OF ITF_AlarmHandler_Config` | FB_EtherCat_NetworkStatus_Config |  |
| `p_itfCfgAlmECatMaster` | `ITF_AlarmHandler_Config` | FB_EtherCat_NetworkStatus_Config |  |

