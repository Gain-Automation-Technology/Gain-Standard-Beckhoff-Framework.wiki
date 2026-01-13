
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/FB_EtherCatMasterDiag.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/FB_EtherCatMasterDiag.TcPOU)


# FB_EtherCatMasterDiag (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Properties](#properties)
- [Methods](#methods)

Function to check the status of an EtherCAT master in the system<br>	This function gives an error message when the EtherCAT master or slave has an error

## Class Diagram
```mermaid
classDiagram
    class FB_EtherCatMasterDiag {
        +i_bReqEnable : BOOL
        +i_bReqReset : BOOL
        +i_itfAlarmCollector : ITF_AlarmCollector
        +i_stNetId : T_AmsNetID
        +i_nDeviceId : UDINT
        +i_bScanActive : BOOL
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_AddToBlackList() : BOOL
        +m_Main()
        +m_RemoveAllFromBlackList() : BOOL
        +m_RemoveFromBlackList() : BOOL
    }

    class FB_BaseExt {
    }

    FB_EtherCatMasterDiag --|> FB_BaseExt : extends
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bReqEnable` | `BOOL` |  | Enable checking. Alarm checking is active |
| `i_bReqReset` | `BOOL` |  | Reset alarms |
| `i_itfAlarmCollector` | `ITF_AlarmCollector` |  | Interface with alarm collector |
| `i_stNetId` | `T_AmsNetID` |  | Net Id of the system |
| `i_nDeviceId` | `UDINT` |  | Device Id of the EtherCat master |
| `i_bScanActive` | `BOOL` |  | Scanning of EtherCat slave is active |











## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_AddToBlackList</strong> → BOOL</summary>

Add a slave to the blacklist. Status of this slave is not checked.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nSlaveAddress` | `UINT` | INPUT | Address of the slave |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_Main</strong></summary>

Auto-generated description for Main.
</details>
<details>
<summary><strong>m_RemoveAllFromBlackList</strong> → BOOL</summary>

Remove all slaves from the blacklist. Status of all slaves are checked.
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_RemoveFromBlackList</strong> → BOOL</summary>

Remove a slave from the blacklist. Status of this slave is checked.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nSlaveAddress` | `UINT` | INPUT | Address of the slave |
#### Returns
**BOOL**
</details>
