# FB_EtherCat_Diag (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/EtherCat_Diagnostics/FB_EtherCat_Diag.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Ethercat/EtherCat_Diagnostics/FB_EtherCat_Diag.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Locals](#locals)
- [Methods](#methods)

## Class Diagram

```mermaid
classDiagram
    class FB_EtherCat_Diag {
        +i_bExtDiagReq: BOOL
        +i_sIPCNetID: T_AmsNetId
        +i_sMasterNetID: T_AmsNetId
        +i_nMasterDevID: UINT
        +i_nSlaveCount: UINT
        +i_nSlaveCountCfg: UINT
        +i_nMasterDevState: WORD
        +i_nChangeCount: UINT
        +i_bAllFrameWcStatesOK: BOOL
        +i_tmTimeout: TIME = TIME#5S0MS
        +q_bEtherCATOK: BOOL
        +q_bFrameWcStateError: BOOL
        +q_bSlaveCountError: BOOL
        +q_bMasterDevStateError: BOOL
        +q_stMasterDevState: ST_ECAT_MasterDevState
        +q_bBusy: BOOL
        +q_bError: BOOL
        +q_nErrorID: UDINT
    }
```


## Related Components

This POU uses the following components:- `E_ECAT_SeqResetSlaves`- `FB_EcGetAllSlaveAddr`- `FB_EcGetAllSlaveStates`- `FB_EcGetConfSlaves`- `FB_EcGetScannedSlaves`- `FB_EcGetSlaveIdentity`- `FB_EcSetSlaveState`- `FB_SeqTimer`- `ST_EcSlaveIdentity`

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bExtDiagReq` |`BOOL`| `` | external diag request |
| `i_sIPCNetID` |`T_AmsNetId`| `` | AmsNetId of the IPC |
| `i_sMasterNetID` |`T_AmsNetId`| `` | AmsNetId of the EtherCAT master device |
| `i_nMasterDevID` |`UINT`| `` |  |
| `i_nSlaveCount` |`UINT`| `` |  |
| `i_nSlaveCountCfg` |`UINT`| `` |  |
| `i_nMasterDevState` |`WORD`| `` |  |
| `i_nChangeCount` |`UINT`| `` |  |
| `i_bAllFrameWcStatesOK` |`BOOL`| `` |  |
| `i_tmTimeout` |`TIME`| `TIME#5S0MS` |  |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bEtherCATOK` |`BOOL`| `` |  |
| `q_bFrameWcStateError` |`BOOL`| `` |  |
| `q_bSlaveCountError` |`BOOL`| `` |  |
| `q_bMasterDevStateError` |`BOOL`| `` |  |
| `q_stMasterDevState` |[ST_ECAT_MasterDevState](ST_ECAT_MasterDevState-%28DUT%29-GBL)| `` |  |
| `q_bBusy` |`BOOL`| `` |  |
| `q_bError` |`BOOL`| `` |  |
| `q_nErrorID` |`UDINT`| `` |  |

## InOuts

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `iq_astDiagSlaveInfo` |`ARRAY[0..3] OF ST_ECAT_SlaveStateInfo`| `` |  |
| `iq_astDiagSlaveInfoScanned` |`ARRAY[0..3] OF ST_ECAT_SlaveStateInfoScanned`| `` |  |
| `iq_arrExcludedSlaveAddresses` |`ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm`| `` | -- Alarm Excluded Slave Addresses |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_nState` |`INT`| `` |  |
| `s_nMasterDevStatePrev` |`WORD`| `` |  |
| `s_nChangeCountPrev` |`UINT`| `` |  |
| `s_bSlaveCountErrorPrev` |`BOOL`| `` |  |
| `s_bAllFrameWcStatesOKPrev` |`BOOL`| `` |  |
| `s_bDiagReq` |`BOOL`| `TRUE` |  |
| `s_nI` |`DINT`| `` |  |
| `s_fbGetSlaveAddresses` |`FB_EcGetAllSlaveAddr`| `` | -- Get Slave Addresses |
| `s_arrSlaveAddresses` |`ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF UINT`| `` |  |
| `s_nNumOfSlavesRead` |`UINT`| `` |  |
| `s_fbGetConfSlaves` |`FB_EcGetConfSlaves`| `` | -- Get Slave config |
| `s_arrEcConfSlaveInfo` |`ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_EcSlaveConfigData`| `` |  |
| `s_nNumOfConfSlavesRead` |`UINT`| `` |  |
| `s_fbGetAllSlaveStates` |`FB_EcGetAllSlaveStates`| `` | -- Get Slave States |
| `s_arrSlaveStates` |`ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_EcSlaveState`| `` |  |
| `s_nTopologyData` |`UINT`| `` | -- Get Topology Data |
| `s_fbGetTopologyData` |`ADSREAD`| `` |  |
| `s_arrTopologyData` |`ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_TopologyData`| `` | -- Check Topology |
| `s_arrDiagIndex` |`ARRAY[0..3] OF UINT`| `` |  |
| `s_arrDiagPort` |`ARRAY[0..3] OF UINT`| `` |  |
| `s_nIdx` |`DINT`| `` |  |
| `s_fbEcGetScannedSlaves` |`FB_EcGetScannedSlaves`| `` | -- Scan Slaves |
| `s_arrScannedSlaveInfo` |`ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_EcSlaveScannedData`| `` |  |
| `s_nScannedSlaves` |`UINT`| `` |  |
| `s_fbGetSlaveIdentity` |`FB_EcGetSlaveIdentity`| `` | -- Get Slave Identities |
| `s_stIdentity` |`ST_EcSlaveIdentity`| `` |  |
| `s_fbGetSlaveName` |`IOF_GetBoxNameByAddr`| `` | -- Get Slave Names |
| `s_sName` |`STRING`| `` |  |
| `s_arrSlaveInfo` |`ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_SlaveStateInfo`| `` |  |
| `s_arrSlaveInfoScanned` |`ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_SlaveStateInfoScanned`| `` |  |
| `s_osrExtDiagReq` |`R_TRIG`| `` | one shot external diag request |
| `s_nTest` |`INT`| `` |  |
| `s_eSeqResetSlave` |[E_ECAT_SeqResetSlaves](E_ECAT_SeqResetSlaves-%28DUT%29-GBL)| `E_ECAT_SeqResetSlaves.INIT` |  |
| `s_fbSeqResetSlaveTimer` |`FB_SeqTimer`| `` |  |
| `s_nSlaveIndex` |`INT`| `` |  |
| `s_fbSetSlaveState` |`FB_EcSetSlaveState`| `` |  |
| `s_bErrorActive` |`BOOL`| `` |  |
| `s_nSlaveState` |`WORD`| `` |  |


## Methods

<details>
<summary><strong>_m_CheckMasterDevState</strong> → BOOL</summary>

Check master dev state

#### Returns
**BOOL**

</details>

<details>
<summary><strong>_m_GetConfSlaves</strong> → BOOL</summary>

Get conf slaves

#### Returns
**BOOL**

</details>

<details>
<summary><strong>_m_GetScannedSlaveName</strong> → BOOL</summary>

Get scanned slave name

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `iq_astExcludedSlaveAddresses` | `ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm` | INOUT |  |
| `iq_astDiagSlaveInfoScanned` | `ARRAY[0..3] OF ST_ECAT_SlaveStateInfoScanned` | INOUT |  |
| `iq_astDiagSlaveInfo` | `ARRAY[0..3] OF ST_ECAT_SlaveStateInfo` | INOUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>_m_GetSlaveAdresses</strong> → BOOL</summary>

Get slave adresses

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `iq_astExcludedSlaveAddresses` | `ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm` | INOUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>_m_GetSlaveIdentity</strong> → BOOL</summary>

Get slave identity

#### Returns
**BOOL**

</details>

<details>
<summary><strong>_m_GetSlaveName</strong> → BOOL</summary>

Get slave name

#### Returns
**BOOL**

</details>

<details>
<summary><strong>_m_GetSlaveStates</strong> → BOOL</summary>

Get slave states

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `iq_astExcludedSlaveAddresses` | `ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm` | INOUT |  |
| `iq_astDiagSlaveInfoScanned` | `ARRAY[0..3] OF ST_ECAT_SlaveStateInfoScanned` | INOUT |  |
| `iq_astDiagSlaveInfo` | `ARRAY[0..3] OF ST_ECAT_SlaveStateInfo` | INOUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>_m_GetTopoData</strong> → BOOL</summary>

Get topo data

#### Returns
**BOOL**

</details>

<details>
<summary><strong>_m_GetTopoDataLen</strong> → BOOL</summary>

Get topo data len

#### Returns
**BOOL**

</details>

<details>
<summary><strong>_m_ResetSlave</strong> → BOOL</summary>

Reset slave

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `iq_astExcludedSlaveAddresses` | `ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm` | INOUT |  |

#### Returns
**BOOL**

</details>

<details>
<summary><strong>_m_ScanSlaves</strong> → BOOL</summary>

Scan slaves

#### Returns
**BOOL**

</details>

