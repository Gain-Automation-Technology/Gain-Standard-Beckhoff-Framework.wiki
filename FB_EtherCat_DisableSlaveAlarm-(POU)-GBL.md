# FB_EtherCat_DisableSlaveAlarm (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/EtherCat_DisableSlaveAlarm/FB_EtherCat_DisableSlaveAlarm.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Ethercat/EtherCat_DisableSlaveAlarm/FB_EtherCat_DisableSlaveAlarm.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [InOuts](#inouts)
- [Locals](#locals)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_EtherCat_DisableSlaveAlarm {
        +i_bReqReset: BOOL
        +i_sEcMasterNetID: T_AmsNetId
        +i_nECAddr: UINT
        +i_bDisableAlarm: BOOL
    }
```


## Related Components

This POU uses the following components:- `E_ECAT_StateChange`- `FB_EcGetSlaveState`- `FB_EcSetSlaveState`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqReset` |`BOOL`| `` | Reset from AlarmManager |
| `i_sEcMasterNetID` |`T_AmsNetId`| `` | AmsNetId of the EtherCat master |
| `i_nECAddr` |`UINT`| `` | EtherCAT Slave Address |
| `i_bDisableAlarm` |`BOOL`| `` | Disable alarms of the EtherCat slave |

## InOuts

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `iq_astExcludedSlaveAddresses` |`ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm`| `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbGetSlaveState` |`FB_EcGetSlaveState`| `` |  |
| `s_fbSetSlaveState` |`FB_EcSetSlaveState`| `` |  |
| `s_bDisableAlarmOld` |`BOOL`| `` | Previous state of i_bDisableAlarm |
| `s_bDisableAlarmOsf` |`BOOL`| `` | One Shot Falling of i_bDisableAlarm |
| `s_bEnableAlarm` |`BOOL`| `` |  |
| `s_nIndex` |`DINT`| `` | index |
| `s_eStatechange` |[E_ECAT_StateChange](E_ECAT_StateChange-%28DUT%29-GBL)| `` |  |


## Methods

<details>
<summary><strong>_m_DisableAlarm</strong> → BOOL</summary>

Disable alarm

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `iq_arrExcludedSlaveAddresses` | `ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm` | INOUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>_m_EnableAlarm</strong> → BOOL</summary>

Enable alarm

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `iq_arrExcludedSlaveAddresses` | `ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm` | INOUT |  |

#### Returns
**BOOL**

</details>

