
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_Master/FB_EtherCat_Master.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_Master/FB_EtherCat_Master.TcPOU)


# FB_EtherCat_Master (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)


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
    }
```

## 📥 Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bReqEnable` | `BOOL` |  | Enable modules and alarms |
| `i_itfConfig` | `ITF_EtherCat_NetworkStatus_Config` |  |  |
| `i_itfAlarmCollector` | `ITF_AlarmCollector_Connector` |  |  |




## 📤 Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_bStaNetworkOk` | `BOOL` |  | Network is Ok |
| `q_sEcMasterNetId` | `T_AmsNetId` |  | AMS NetId |




## 🔄 InOuts
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `iq_astExcludedSlaveAddresses` | `ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm` |  |  |


