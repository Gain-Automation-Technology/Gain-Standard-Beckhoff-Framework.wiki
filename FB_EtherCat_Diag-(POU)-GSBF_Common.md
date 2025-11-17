
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_Diagnostics/FB_EtherCat_Diag.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_Diagnostics/FB_EtherCat_Diag.TcPOU)

# FB_EtherCat_Diag (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [InOuts](#inouts)- [Locals](#locals)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_EtherCat_Diag {
        +i_bExtDiagReq : BOOL
        +i_sIPCNetID : T_AmsNetId
        +i_sMasterNetID : T_AmsNetId
        +i_nMasterDevID : UINT
        +i_nSlaveCount : UINT
        +i_nSlaveCountCfg : UINT
        +i_nMasterDevState : WORD
        +i_nChangeCount : UINT
        +i_bAllFrameWcStatesOK : BOOL
        +i_tmTimeout : TIME
        +q_bEtherCATOK : BOOL
        +q_bFrameWcStateError : BOOL
        +q_bSlaveCountError : BOOL
        +q_bMasterDevStateError : BOOL
        +q_stMasterDevState : ST_ECAT_MasterDevState
        +q_bBusy : BOOL
        +q_bError : BOOL
        +q_nErrorID : UDINT
        +iq_astDiagSlaveInfo : ARRAY[0..3] OF ST_ECAT_SlaveStateInfo
        +iq_astDiagSlaveInfoScanned : ARRAY[0..3] OF ST_ECAT_SlaveStateInfoScanned
        +iq_arrExcludedSlaveAddresses : ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm
        +s_nState : INT
        +s_nMasterDevStatePrev : WORD
        +s_nChangeCountPrev : UINT
        +s_bSlaveCountErrorPrev : BOOL
        +s_bAllFrameWcStatesOKPrev : BOOL
        +s_bDiagReq : BOOL
        +s_nI : DINT
        +s_fbGetSlaveAddresses : FB_EcGetAllSlaveAddr
        +s_arrSlaveAddresses : ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF UINT
        +s_nNumOfSlavesRead : UINT
        +s_fbGetConfSlaves : FB_EcGetConfSlaves
        +s_arrEcConfSlaveInfo : ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_EcSlaveConfigData
        +s_nNumOfConfSlavesRead : UINT
        +s_fbGetAllSlaveStates : FB_EcGetAllSlaveStates
        +s_arrSlaveStates : ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_EcSlaveState
        +s_nTopologyData : UINT
        +s_fbGetTopologyData : ADSREAD
        +s_arrTopologyData : ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_TopologyData
        +s_arrDiagIndex : ARRAY[0..3] OF UINT
        +s_arrDiagPort : ARRAY[0..3] OF UINT
        +s_nIdx : DINT
        +s_fbEcGetScannedSlaves : FB_EcGetScannedSlaves
        +s_arrScannedSlaveInfo : ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_EcSlaveScannedData
        +s_nScannedSlaves : UINT
        +s_fbGetSlaveIdentity : FB_EcGetSlaveIdentity
        +s_stIdentity : ST_EcSlaveIdentity
        +s_fbGetSlaveName : IOF_GetBoxNameByAddr
        +s_sName : STRING
        +s_arrSlaveInfo : ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_SlaveStateInfo
        +s_arrSlaveInfoScanned : ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_SlaveStateInfoScanned
        +s_osrExtDiagReq : R_TRIG
        +s_nTest : INT
        +s_eSeqResetSlave : E_ECAT_SeqResetSlaves
        +s_fbSeqResetSlaveTimer : FB_SeqTimer
        +s_nSlaveIndex : INT
        +s_fbSetSlaveState : FB_EcSetSlaveState
        +s_bErrorActive : BOOL
        +s_nSlaveState : WORD
    }
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| [iq_arrExcludedSlaveAddresses](ST_ECAT_ExcludeSlaveAlarm-%28DUT%29-GSBF_Common) | InOut | ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm | FB_EtherCat_Diag | -- Alarm Excluded Slave Addresses |
| [iq_astDiagSlaveInfo](ST_ECAT_SlaveStateInfo-%28DUT%29-GSBF_Common) | InOut | ARRAY[0..3] OF ST_ECAT_SlaveStateInfo | FB_EtherCat_Diag |  |
| [iq_astDiagSlaveInfoScanned](ST_ECAT_SlaveStateInfoScanned-%28DUT%29-GSBF_Common) | InOut | ARRAY[0..3] OF ST_ECAT_SlaveStateInfoScanned | FB_EtherCat_Diag |  |
| i_bAllFrameWcStatesOK | Input | BOOL | FB_EtherCat_Diag |  |
| i_bExtDiagReq | Input | BOOL | FB_EtherCat_Diag | external diag request |
| i_nChangeCount | Input | UINT | FB_EtherCat_Diag |  |
| i_nMasterDevID | Input | UINT | FB_EtherCat_Diag |  |
| i_nMasterDevState | Input | WORD | FB_EtherCat_Diag |  |
| i_nSlaveCount | Input | UINT | FB_EtherCat_Diag |  |
| i_nSlaveCountCfg | Input | UINT | FB_EtherCat_Diag |  |
| i_sIPCNetID | Input | T_AmsNetId | FB_EtherCat_Diag | AmsNetId of the IPC |
| i_sMasterNetID | Input | T_AmsNetId | FB_EtherCat_Diag | AmsNetId of the EtherCAT master device |
| i_tmTimeout | Input | TIME | FB_EtherCat_Diag |  |
| q_bBusy | Output | BOOL | FB_EtherCat_Diag |  |
| q_bError | Output | BOOL | FB_EtherCat_Diag |  |
| q_bEtherCATOK | Output | BOOL | FB_EtherCat_Diag |  |
| q_bFrameWcStateError | Output | BOOL | FB_EtherCat_Diag |  |
| q_bMasterDevStateError | Output | BOOL | FB_EtherCat_Diag |  |
| q_bSlaveCountError | Output | BOOL | FB_EtherCat_Diag |  |
| q_nErrorID | Output | UDINT | FB_EtherCat_Diag |  |
| [q_stMasterDevState](ST_ECAT_MasterDevState-%28DUT%29-GSBF_Common) | Output | ST_ECAT_MasterDevState | FB_EtherCat_Diag |  |


## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_bExtDiagReq` | `BOOL` | external diag request |
| `i_sIPCNetID` | `T_AmsNetId` | AmsNetId of the IPC |
| `i_sMasterNetID` | `T_AmsNetId` | AmsNetId of the EtherCAT master device |
| `i_nMasterDevID` | `UINT` |  |
| `i_nSlaveCount` | `UINT` |  |
| `i_nSlaveCountCfg` | `UINT` |  |
| `i_nMasterDevState` | `WORD` |  |
| `i_nChangeCount` | `UINT` |  |
| `i_bAllFrameWcStatesOK` | `BOOL` |  |
| `i_tmTimeout` | `TIME` |  |

## Outputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_bEtherCATOK` | `BOOL` |  |
| `q_bFrameWcStateError` | `BOOL` |  |
| `q_bSlaveCountError` | `BOOL` |  |
| `q_bMasterDevStateError` | `BOOL` |  |
| `q_stMasterDevState` | [ST_ECAT_MasterDevState](ST_ECAT_MasterDevState-%28DUT%29-GSBF_Common) |  |
| `q_bBusy` | `BOOL` |  |
| `q_bError` | `BOOL` |  |
| `q_nErrorID` | `UDINT` |  |

## InOuts

| Name | Type | Description |
| ---- | ---- | ----------- |
| `iq_astDiagSlaveInfo` | [ARRAY[0..3] OF ST_ECAT_SlaveStateInfo](ST_ECAT_SlaveStateInfo-%28DUT%29-GSBF_Common) |  |
| `iq_astDiagSlaveInfoScanned` | [ARRAY[0..3] OF ST_ECAT_SlaveStateInfoScanned](ST_ECAT_SlaveStateInfoScanned-%28DUT%29-GSBF_Common) |  |
| `iq_arrExcludedSlaveAddresses` | [ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm](ST_ECAT_ExcludeSlaveAlarm-%28DUT%29-GSBF_Common) | -- Alarm Excluded Slave Addresses |

## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_nState` | `INT` |  |
| `s_nMasterDevStatePrev` | `WORD` |  |
| `s_nChangeCountPrev` | `UINT` |  |
| `s_bSlaveCountErrorPrev` | `BOOL` |  |
| `s_bAllFrameWcStatesOKPrev` | `BOOL` |  |
| `s_bDiagReq` | `BOOL` |  |
| `s_nI` | `DINT` |  |
| `s_fbGetSlaveAddresses` | `FB_EcGetAllSlaveAddr` | -- Get Slave Addresses |
| `s_arrSlaveAddresses` | `ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF UINT` |  |
| `s_nNumOfSlavesRead` | `UINT` |  |
| `s_fbGetConfSlaves` | `FB_EcGetConfSlaves` | -- Get Slave config |
| `s_arrEcConfSlaveInfo` | `ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_EcSlaveConfigData` |  |
| `s_nNumOfConfSlavesRead` | `UINT` |  |
| `s_fbGetAllSlaveStates` | `FB_EcGetAllSlaveStates` | -- Get Slave States |
| `s_arrSlaveStates` | `ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_EcSlaveState` |  |
| `s_nTopologyData` | `UINT` | -- Get Topology Data |
| `s_fbGetTopologyData` | `ADSREAD` |  |
| `s_arrTopologyData` | [ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_TopologyData](ST_ECAT_TopologyData-%28DUT%29-GSBF_Common) | -- Check Topology |
| `s_arrDiagIndex` | `ARRAY[0..3] OF UINT` |  |
| `s_arrDiagPort` | `ARRAY[0..3] OF UINT` |  |
| `s_nIdx` | `DINT` |  |
| `s_fbEcGetScannedSlaves` | `FB_EcGetScannedSlaves` | -- Scan Slaves |
| `s_arrScannedSlaveInfo` | `ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_EcSlaveScannedData` |  |
| `s_nScannedSlaves` | `UINT` |  |
| `s_fbGetSlaveIdentity` | `FB_EcGetSlaveIdentity` | -- Get Slave Identities |
| `s_stIdentity` | `ST_EcSlaveIdentity` |  |
| `s_fbGetSlaveName` | `IOF_GetBoxNameByAddr` | -- Get Slave Names |
| `s_sName` | `STRING` |  |
| `s_arrSlaveInfo` | [ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_SlaveStateInfo](ST_ECAT_SlaveStateInfo-%28DUT%29-GSBF_Common) |  |
| `s_arrSlaveInfoScanned` | [ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_SlaveStateInfoScanned](ST_ECAT_SlaveStateInfoScanned-%28DUT%29-GSBF_Common) |  |
| `s_osrExtDiagReq` | `R_TRIG` | one shot external diag request |
| `s_nTest` | `INT` |  |
| `s_eSeqResetSlave` | [E_ECAT_SeqResetSlaves](E_ECAT_SeqResetSlaves-%28DUT%29-GSBF_Common) |  |
| `s_fbSeqResetSlaveTimer` | [FB_SeqTimer](FB_SeqTimer-%28POU%29-GSBF_Common) |  |
| `s_nSlaveIndex` | `INT` |  |
| `s_fbSetSlaveState` | `FB_EcSetSlaveState` |  |
| `s_bErrorActive` | `BOOL` |  |
| `s_nSlaveState` | `WORD` |  |



