
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_Diagnostics/FB_EtherCat_Diag.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_Diagnostics/FB_EtherCat_Diag.TcPOU)


# FB_EtherCat_Diag (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)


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

## 📥 Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bExtDiagReq` | `BOOL` |  | external diag request |
| `i_sIPCNetID` | `T_AmsNetId` |  | AmsNetId of the IPC |
| `i_sMasterNetID` | `T_AmsNetId` |  | AmsNetId of the EtherCAT master device |
| `i_nMasterDevID` | `UINT` |  |  |
| `i_nSlaveCount` | `UINT` |  |  |
| `i_nSlaveCountCfg` | `UINT` |  |  |
| `i_nMasterDevState` | `WORD` |  |  |
| `i_nChangeCount` | `UINT` |  |  |
| `i_bAllFrameWcStatesOK` | `BOOL` |  |  |
| `i_tmTimeout` | `TIME` |  |  |




## 📤 Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_bEtherCATOK` | `BOOL` |  |  |
| `q_bFrameWcStateError` | `BOOL` |  |  |
| `q_bSlaveCountError` | `BOOL` |  |  |
| `q_bMasterDevStateError` | `BOOL` |  |  |
| `q_stMasterDevState` | `ST_ECAT_MasterDevState` |  |  |
| `q_bBusy` | `BOOL` |  |  |
| `q_bError` | `BOOL` |  |  |
| `q_nErrorID` | `UDINT` |  |  |




## 🔄 InOuts
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `iq_astDiagSlaveInfo` | `ARRAY[0..3] OF ST_ECAT_SlaveStateInfo` |  |  |
| `iq_astDiagSlaveInfoScanned` | `ARRAY[0..3] OF ST_ECAT_SlaveStateInfoScanned` |  |  |
| `iq_arrExcludedSlaveAddresses` | `ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm` |  | -- Alarm Excluded Slave Addresses |


