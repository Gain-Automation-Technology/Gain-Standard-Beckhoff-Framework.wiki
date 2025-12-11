
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_DisableSlaveAlarm/FB_EtherCat_DisableSlaveAlarm.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_DisableSlaveAlarm/FB_EtherCat_DisableSlaveAlarm.TcPOU)


# FB_EtherCat_DisableSlaveAlarm (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [InOuts](#inouts)


## Class Diagram
```mermaid
classDiagram
    class FB_EtherCat_DisableSlaveAlarm {
        +i_bReqReset : BOOL
        +i_sEcMasterNetID : T_AmsNetId
        +i_nECAddr : UINT
        +i_bDisableAlarm : BOOL
        +iq_astExcludedSlaveAddresses : ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm
    }
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bReqReset` | `BOOL` |  | Reset from AlarmManager |
| `i_sEcMasterNetID` | `T_AmsNetId` |  | AmsNetId of the EtherCat master |
| `i_nECAddr` | `UINT` |  | EtherCAT Slave Address |
| `i_bDisableAlarm` | `BOOL` |  | Disable alarms of the EtherCat slave |








## InOuts
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `iq_astExcludedSlaveAddresses` | `ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm` |  |  |


