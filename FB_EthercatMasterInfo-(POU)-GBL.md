
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/EtherCat_MasterInfo/FB_EthercatMasterInfo.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Ethercat/EtherCat_MasterInfo/FB_EthercatMasterInfo.TcPOU)

# FB_EthercatMasterInfo (FUNCTION_BLOCK)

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


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| q_nCfgSlaveCount | Output | UINT | FB_EthercatMasterInfo | Number of configured slaves at the Ethercat Master |
| q_nDeviceId | Output | UINT | FB_EthercatMasterInfo | Device ID of the Ethercat Master |
| q_sAmsNetId | Output | T_AmsNetId | FB_EthercatMasterInfo | AMS net ID of the Ethercat Master |



## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_sAmsNetId` | `T_AmsNetId` | `` | AMS net ID of the Ethercat Master |
| `q_nDeviceId` | `UINT` | `` | Device ID of the Ethercat Master |
| `q_nCfgSlaveCount` | `UINT` | `` | Number of configured slaves at the Ethercat Master |



