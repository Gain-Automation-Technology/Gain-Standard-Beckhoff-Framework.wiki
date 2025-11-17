
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_DisableSlaveAlarm/FB_EtherCat_DisableSlaveAlarm.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_DisableSlaveAlarm/FB_EtherCat_DisableSlaveAlarm.TcPOU)

# FB_EtherCat_DisableSlaveAlarm (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [InOuts](#inouts)- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_EtherCat_DisableSlaveAlarm {
        +i_bReqReset : BOOL
        +i_sEcMasterNetID : T_AmsNetId
        +i_nECAddr : UINT
        +i_bDisableAlarm : BOOL
        +iq_astExcludedSlaveAddresses : ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm
        +s_fbGetSlaveState : FB_EcGetSlaveState
        +s_fbSetSlaveState : FB_EcSetSlaveState
        +s_bDisableAlarmOld : BOOL
        +s_bDisableAlarmOsf : BOOL
        +s_bEnableAlarm : BOOL
        +s_nIndex : DINT
        +s_eStatechange : E_ECAT_StateChange
    }
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| [iq_astExcludedSlaveAddresses](ST_ECAT_ExcludeSlaveAlarm-%28DUT%29-GSBF_Common) | InOut | ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm | FB_EtherCat_DisableSlaveAlarm |  |
| i_bDisableAlarm | Input | BOOL | FB_EtherCat_DisableSlaveAlarm | Disable alarms of the EtherCat slave |
| i_bReqReset | Input | BOOL | FB_EtherCat_DisableSlaveAlarm | Reset from AlarmManager |
| i_nECAddr | Input | UINT | FB_EtherCat_DisableSlaveAlarm | EtherCAT Slave Address |
| i_sEcMasterNetID | Input | T_AmsNetId | FB_EtherCat_DisableSlaveAlarm | AmsNetId of the EtherCat master |


## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_bReqReset` | `BOOL` | Reset from AlarmManager |
| `i_sEcMasterNetID` | `T_AmsNetId` | AmsNetId of the EtherCat master |
| `i_nECAddr` | `UINT` | EtherCAT Slave Address |
| `i_bDisableAlarm` | `BOOL` | Disable alarms of the EtherCat slave |


## InOuts

| Name | Type | Description |
| ---- | ---- | ----------- |
| `iq_astExcludedSlaveAddresses` | [ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm](ST_ECAT_ExcludeSlaveAlarm-%28DUT%29-GSBF_Common) |  |

## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_fbGetSlaveState` | `FB_EcGetSlaveState` |  |
| `s_fbSetSlaveState` | `FB_EcSetSlaveState` |  |
| `s_bDisableAlarmOld` | `BOOL` | Previous state of i_bDisableAlarm |
| `s_bDisableAlarmOsf` | `BOOL` | One Shot Falling of i_bDisableAlarm |
| `s_bEnableAlarm` | `BOOL` |  |
| `s_nIndex` | `DINT` | index |
| `s_eStatechange` | [E_ECAT_StateChange](E_ECAT_StateChange-%28DUT%29-GSBF_Common) |  |



