
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/_Alarms/FB_EtherCatMasterDiag_Alarms.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/_Alarms/FB_EtherCatMasterDiag_Alarms.TcPOU)


# FB_EtherCatMasterDiag_Alarms (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_EtherCatMasterDiag_Alarms {
        +i_bReqEnableHmiControls : BOOL [FB_BaseExt]
        +p_itfAlmMasterEtherCat : ITF_AlarmHandler
        +p_itfAlmSlaveEtherCat : ITF_AlarmHandler
        +p_bEnableHmiControls : BOOL [FB_BaseExt]
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_Main() [FB_BaseExt]
    }

    class FB_BaseExt {
    }

    FB_EtherCatMasterDiag_Alarms --|> FB_BaseExt : extends

    class ITF_FB_EtherCatMasterDiag_Alarms {
        <<interface>>
    }

    FB_EtherCatMasterDiag_Alarms ..|> ITF_FB_EtherCatMasterDiag_Alarms : implements
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bReqEnableHmiControls` | `BOOL` | FB_BaseExt | Allow manual control from HMI block |









## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfAlmMasterEtherCat` | `ITF_AlarmHandler` |  | Get Alarm |
| `p_itfAlmSlaveEtherCat` | `ITF_AlarmHandler` |  | Get Alarm |
| `p_bEnableHmiControls` | `BOOL` | FB_BaseExt |  |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_BaseExt-%28POU%29-GSBF_Common">FB_BaseExt</a>)</em></strong></summary>

Main method of the FB
</details>
