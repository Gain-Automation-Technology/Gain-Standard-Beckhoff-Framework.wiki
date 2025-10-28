

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_EthercatMasterInfo (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/EtherCat_MasterInfo/FB_EthercatMasterInfo.TcPOU](GBL/POUs/5_Auxiliary/Ethercat/EtherCat_MasterInfo/FB_EthercatMasterInfo.TcPOU)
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
| `q_sAmsNetId` | `T_AmsNetId` | `` | AMS net ID of the Ethercat Master |
| `q_nDeviceId` | `UINT` | `` | Device ID of the Ethercat Master |
| `q_nCfgSlaveCount` | `UINT` | `` | Number of configured slaves at the Ethercat Master |



