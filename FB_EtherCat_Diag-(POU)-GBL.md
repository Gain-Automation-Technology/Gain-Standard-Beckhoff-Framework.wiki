
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_EtherCat_Diag (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/EtherCat_Diagnostics/FB_EtherCat_Diag.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Ethercat/EtherCat_Diagnostics/FB_EtherCat_Diag.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Methods](#methods)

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
    }
```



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


