
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_EthercatMasterInfo (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/EtherCat_MasterInfo/FB_EthercatMasterInfo.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Ethercat/EtherCat_MasterInfo/FB_EthercatMasterInfo.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Outputs](#outputs)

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

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_sAmsNetId` |`T_AmsNetId`| `` | AMS net ID of the Ethercat Master |
| `q_nDeviceId` |`UINT`| `` | Device ID of the Ethercat Master |
| `q_nCfgSlaveCount` |`UINT`| `` | Number of configured slaves at the Ethercat Master |


