
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/FB_EthercatDiagnositics.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/FB_EthercatDiagnositics.TcPOU)


# FB_EthercatDiagnositics (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_EthercatDiagnositics {
        +i_bReqEnable : BOOL
        +i_bReqReset : BOOL
        +i_itfAlarmCollector : ITF_AlarmCollector
        +i_bReqEnableHmiControls : BOOL [FB_BaseExt]
        +p_bEnableHmiControls : BOOL [FB_BaseExt]
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_AddToBlackList() : BOOL
        +m_Main()
        +m_RemoveFromBlackList() : BOOL
    }

    class FB_BaseExt {
    }

    FB_EthercatDiagnositics --|> FB_BaseExt : extends
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bReqEnable` | `BOOL` |  |  |
| `i_bReqReset` | `BOOL` |  |  |
| `i_itfAlarmCollector` | `ITF_AlarmCollector` |  |  |
| `i_bReqEnableHmiControls` | `BOOL` | FB_BaseExt | Allow manual control from HMI block |









## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bEnableHmiControls` | `BOOL` | FB_BaseExt |  |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods
<details>
<summary><strong>m_AddToBlackList</strong> → BOOL</summary>

Auto-generated description for AddToBlackList (returns BOOL).
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nMasterAddress` | `UDINT` | INPUT |  |
| `i_nSlaveAddress` | `UINT` | INPUT |  |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_Main</strong></summary>

Data readed
</details>
<details>
<summary><strong>m_RemoveFromBlackList</strong> → BOOL</summary>

Auto-generated description for RemoveFromBlackList (returns BOOL).
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nMasterAddress` | `UDINT` | INPUT |  |
| `i_nSlaveAddress` | `UINT` | INPUT |  |
#### Returns
**BOOL**
</details>
