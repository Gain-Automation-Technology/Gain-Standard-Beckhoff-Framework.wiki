# FB_EtherCat_Master (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/EtherCat_Master/FB_EtherCat_Master.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Ethercat/EtherCat_Master/FB_EtherCat_Master.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Locals](#locals)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_EtherCat_Master {
        +i_bReqEnable: BOOL
        +i_stConfig: ST_ECAT_Master_Config
        +i_itfAlarmCollector: ITF_AlarmCollector_Connector
        +q_bStaNetworkOk: BOOL
        +q_sEcMasterNetId: T_AmsNetId
        +p_itfSourceInfo
    }
```


## Related Components

This POU uses the following components:- `FB_AlarmHandler`- `FB_EtherCat_Diag`- `ITF_AlarmCollector_Connector`- `ST_ECAT_Master_Config`- `ST_ECAT_MasterDevState`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqEnable` |`BOOL`| `` | Enable modules and alarms |
| `i_stConfig` |[ST_ECAT_Master_Config](ST_ECAT_Master_Config-%28DUT%29-GBL)| `` |  |
| `i_itfAlarmCollector` |`ITF_AlarmCollector_Connector`| `` |  |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaNetworkOk` |`BOOL`| `` | Network is Ok |
| `q_sEcMasterNetId` |`T_AmsNetId`| `` | AMS NetId |

## InOuts

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `iq_astExcludedSlaveAddresses` |`ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm`| `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bInit` |`BOOL`| `TRUE` | init block |
| `s_nResetStep` |`INT`| `0` | reset step ECatMaster |
| `s_bNetworkOk` |`BOOL`| `` |  |
| `s_tonNetWorkOk` |`TON`| `` |  |
| `s_nIndex` |`INT`| `` |  |
| `s_fbSourceInfo` |`fb_TcSourceInfo`| `` |  |
| `s_fbECatMasterReset` |`IOF_DeviceReset`| `` | Devices |
| `s_fbAlmECatMaster` |`FB_AlarmHandler`| `` | Ethercat master error |
| `s_fbAlmECatSlaveDiag` |`ARRAY[0..3] OF FB_AlarmHandler`| `` | Ethercat slave error |
| `s_tofDisableAlarms` |`TOF`| `` |  |
| `s_fbEtherCATFrameDiag` |`ARRAY[0..GVL_Network.g_nLASTETHERCATFRAMESTATE] OF FB_EtherCat_FrameDiag`| `` | / ******************* EtherCAT Frame ***************************** |
| `s_bFrameWcStateOK` |`ARRAY[0..GVL_Network.g_nLASTETHERCATFRAMESTATE] OF BOOL`| `` |  |
| `s_wReqZeroMask` |`ARRAY[0..GVL_Network.g_nLASTETHERCATFRAMESTATE] OF WORD`| `` | clear bit to ignore datagram error |
| `s_nFrameIndex` |`INT`| `` |  |
| `s_bAllFrameWcStatesOK` |`BOOL`| `` |  |
| `s_fbEtherCATDiag` |`FB_EtherCat_Diag`| `` | ******************* EtherCAT Diag ***************************** |
| `s_bEtherCATOK` |`BOOL`| `` |  |
| `s_bFrameWcStateError` |`BOOL`| `` |  |
| `s_bSlaveCountError` |`BOOL`| `` |  |
| `s_bMasterDevStateError` |`BOOL`| `` |  |
| `s_stMasterDevState` |[ST_ECAT_MasterDevState](ST_ECAT_MasterDevState-%28DUT%29-GBL)| `` |  |
| `s_bBusy` |`BOOL`| `` |  |
| `s_bError` |`BOOL`| `` |  |
| `s_nErrorID` |`UDINT`| `` |  |
| `s_sEcMasterNetId` |`T_AmsNetId`| `` |  |
| `s_arrExcludedSlaveAddresses` |`ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm`| `` | general variables |
| `s_arrDiagSlaveInfo` |`ARRAY[0..3] OF ST_ECAT_SlaveStateInfo`| `` |  |
| `s_arrDiagSlaveInfoScanned` |`ARRAY[0..3] OF ST_ECAT_SlaveStateInfoScanned`| `` |  |
| `s_nEtherCatResetErrors` |`UDINT`| `` |  |


## Methods

<details>
<summary><strong>_m_Alarms</strong></summary>

Monitor alarm conditions

</details>

<details>
<summary><strong>_m_Init</strong></summary>

Module initialization, set initial data.

</details>

<details>
<summary><strong>_m_MainDiag</strong></summary>

Monitor alarm conditions

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `iq_astExcludedSlaveAddresses` | `ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm` | INOUT |  |

</details>

## Properties

<details>
<summary><strong>p_itfSourceInfo</strong></summary>

```st
PROPERTY p_itfSourceInfo
```

</details>

