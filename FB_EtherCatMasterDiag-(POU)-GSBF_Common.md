
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/FB_EtherCatMasterDiag.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/FB_EtherCatMasterDiag.TcPOU)


# FB_EtherCatMasterDiag (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_EtherCatMasterDiag {
        +m_AddToBlackList()
        +m_Main()
        +m_RemoveFromBlackList()
        +p_sInstancePath : FB_Base
        +i_bReqEnable : BOOL
        +i_bReqReset : BOOL
        +i_itfAlarmCollector : ITF_AlarmCollector
        +i_stNetId : T_AmsNetID
        +i_nDeviceId : UDINT
        +i_bScanActive : BOOL
    }

    class FB_BaseExt {
    }

    FB_EtherCatMasterDiag --|> FB_BaseExt : extends
```







## Inputs
| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_bReqEnable` | `BOOL` |  |
| `i_bReqReset` | `BOOL` |  |
| `i_itfAlarmCollector` | `` |  |
| `i_stNetId` | `` |  |
| `i_nDeviceId` | `UDINT` |  |
| `i_bScanActive` | `BOOL` |  |









## Properties
| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sInstancePath` | `` | FB_Base |  |

## Methods
<details>
<summary><strong>m_AddToBlackList</strong> → BOOL</summary>

Add to black list
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_SlaveAddress` | `UINT` | INPUT |  |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method implementation
</details>
<details>
<summary><strong>m_RemoveFromBlackList</strong> → BOOL</summary>

Remove from black list
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_SlaveAddress` | `UINT` | INPUT |  |
#### Returns
**BOOL**
</details>
