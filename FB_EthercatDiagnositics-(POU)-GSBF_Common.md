
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/FB_EthercatDiagnositics.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/FB_EthercatDiagnositics.TcPOU)


# FB_EthercatDiagnositics (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Properties](#properties)
- [Methods](#methods)

Function to check the status of an entire EtherCAat system<br>	It check the status all masters and slave in the system.<br>	There is a possibility to add slave modules to a blacklist to ignore them

## Class Diagram
```mermaid
classDiagram
    class FB_EthercatDiagnositics {
        +i_bReqEnable : BOOL
        +i_bReqReset : BOOL
        +i_itfAlarmCollector : ITF_AlarmCollector
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_AddToBlackList() : BOOL
        +m_Main()
        +m_RemoveAllFromBlackList() : BOOL
        +m_RemoveFromBlackList() : BOOL
    }

    class FB_BaseExt {
    }

    FB_EthercatDiagnositics --|> FB_BaseExt : extends
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bReqEnable` | `BOOL` |  | Enable checking. Alarm checking is active |
| `i_bReqReset` | `BOOL` |  | Reset alarms |
| `i_itfAlarmCollector` | `ITF_AlarmCollector` |  | Interface with alarm collector |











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
| `i_nMasterAddress` | `UDINT` | INPUT | Address/Device Id of the master |
| `i_nSlaveAddress` | `UINT` | INPUT | Address of the slave |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_Main</strong></summary>

Data readed
</details>
<details>
<summary><strong>m_RemoveAllFromBlackList</strong> → BOOL</summary>

Remove all slaves of a master from the blacklist. Status of all slaves are checked.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nMasterAddress` | `UDINT` | INPUT | Address/Device Id of the master |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_RemoveFromBlackList</strong> → BOOL</summary>

Remove a slave to the blacklist. Status of this slave is not checked.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_nMasterAddress` | `UDINT` | INPUT | Address/Device Id of the master |
| `i_nSlaveAddress` | `UINT` | INPUT | Address of the slave |
#### Returns
**BOOL**
</details>
