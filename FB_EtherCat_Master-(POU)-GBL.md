
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/EtherCat_Master/FB_EtherCat_Master.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Ethercat/EtherCat_Master/FB_EtherCat_Master.TcPOU)

# FB_EtherCat_Master (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [InOuts](#inouts)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_EtherCat_Master {
        +i_bReqEnable : BOOL
        +i_itfConfig : ITF_EtherCat_NetworkStatus_Config
        +i_itfAlarmCollector : ITF_AlarmCollector_Connector
        +q_bStaNetworkOk : BOOL
        +q_sEcMasterNetId : T_AmsNetId
        +iq_astExcludedSlaveAddresses : ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm
        +s_bInit : BOOL
        +s_nResetStep : INT
        +s_bNetworkOk : BOOL
        +s_tonNetWorkOk : TON
        +s_nIndex : INT
        +s_fbECatMasterReset : IOF_DeviceReset
        +s_fbAlmECatMaster : FB_AlarmHandler
        +s_afbAlmECatSlaveDiag : ARRAY[0..3] OF FB_AlarmHandler
        +s_tofDisableAlarms : TOF
        +s_fbEtherCATFrameDiag : ARRAY[0..GVL_Network.g_nLASTETHERCATFRAMESTATE] OF FB_EtherCat_FrameDiag
        +s_bFrameWcStateOK : ARRAY[0..GVL_Network.g_nLASTETHERCATFRAMESTATE] OF BOOL
        +s_wReqZeroMask : ARRAY[0..GVL_Network.g_nLASTETHERCATFRAMESTATE] OF WORD
        +s_nFrameIndex : INT
        +s_bAllFrameWcStatesOK : BOOL
        +s_fbEtherCATDiag : FB_EtherCat_Diag
        +s_bEtherCATOK : BOOL
        +s_bFrameWcStateError : BOOL
        +s_bSlaveCountError : BOOL
        +s_bMasterDevStateError : BOOL
        +s_stMasterDevState : ST_ECAT_MasterDevState
        +s_bBusy : BOOL
        +s_bError : BOOL
        +s_nErrorID : UDINT
        +s_sEcMasterNetId : T_AmsNetId
        +s_arrExcludedSlaveAddresses : ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm
        +s_arrDiagSlaveInfo : ARRAY[0..3] OF ST_ECAT_SlaveStateInfo
        +s_arrDiagSlaveInfoScanned : ARRAY[0..3] OF ST_ECAT_SlaveStateInfoScanned
        +s_nEtherCatResetErrors : UDINT
    }
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| [iq_astExcludedSlaveAddresses](ST_ECAT_ExcludeSlaveAlarm-%28DUT%29-GBL) | InOut | ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm | FB_EtherCat_Master |  |
| i_bReqEnable | Input | BOOL | FB_EtherCat_Master | Enable modules and alarms |
| i_itfAlarmCollector | Input | ITF_AlarmCollector_Connector | FB_EtherCat_Master |  |
| [i_itfConfig](ITF_EtherCat_NetworkStatus_Config-%28ITF%29-GBL) | Input | ITF_EtherCat_NetworkStatus_Config | FB_EtherCat_Master |  |
| q_bStaNetworkOk | Output | BOOL | FB_EtherCat_Master | Network is Ok |
| q_sEcMasterNetId | Output | T_AmsNetId | FB_EtherCat_Master | AMS NetId |


## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqEnable` | `BOOL` | `` | Enable modules and alarms |
| `i_itfConfig` | [ITF_EtherCat_NetworkStatus_Config](ITF_EtherCat_NetworkStatus_Config-%28ITF%29-GBL) | `` |  |
| `i_itfAlarmCollector` | `ITF_AlarmCollector_Connector` | `` |  |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaNetworkOk` | `BOOL` | `` | Network is Ok |
| `q_sEcMasterNetId` | `T_AmsNetId` | `` | AMS NetId |

## InOuts

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `iq_astExcludedSlaveAddresses` | [ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm](ST_ECAT_ExcludeSlaveAlarm-%28DUT%29-GBL) | `` |  |


