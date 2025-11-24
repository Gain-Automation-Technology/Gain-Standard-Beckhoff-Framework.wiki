
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_MasterInfo/FB_EthercatMasterInfo.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_MasterInfo/FB_EthercatMasterInfo.TcPOU)


# FB_EthercatMasterInfo (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
- [Methods](#methods)

FB to get information/Diagnostics about an Ethercat master device
Link the EtherCAT Master Diagnosis inputs to the infodata at the hardware device

## Class Diagram
```mermaid
classDiagram
    class FB_EthercatMasterInfo {
        +q_sAmsNetId : T_AmsNetId
        +q_nDeviceId : UINT
        +q_nCfgSlaveCount : UINT
    }
```







## Outputs
| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_sAmsNetId` | `T_AmsNetId` | AMS net ID of the Ethercat Master |
| `q_nDeviceId` | `UINT` | Device ID of the Ethercat Master |
| `q_nCfgSlaveCount` | `UINT` | Number of configured slaves at the Ethercat Master |




