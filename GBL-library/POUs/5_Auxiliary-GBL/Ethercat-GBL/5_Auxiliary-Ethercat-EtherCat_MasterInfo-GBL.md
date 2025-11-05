
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# 5 Auxiliary-GBL / Ethercat-GBL / Ether Cat Master Info-GBL (GBL)

## Implementation
📖 **Related POU:** [FB_EthercatMasterInfo](FB_EthercatMasterInfo-(POU)-GBL)
___
# Introduction
Collects information about an EtherCat Master. In general being used for diagnostics.
___
# When to use this function
Note that this function is already declared and called at [System](1_Management_Layer-System-GBL). So there is no need to call it again.
Use the information from this function wherever needed in the project through [System](1_Management_Layer-System-GBL).
___
# Hardware
This manager is connected to hardware by the following IO:
| Name | Type | Description | Optional |
|:------------|:-----------:|:----------|:----------:|
| I_sEcMasterAmsNetId | T_AmsNetIdArr |  | No |
| I_nEcMasterDeviceId| UINT |  | No |
| I_nEcMasterCfgSlaveCount | UINT |  | No |

![EtherCat_MasterInfo_Linking.png](./EtherCat_MasterInfo/.attachments/EtherCat_MasterInfo_Linking.png)
___
# How to implement this function
## Declaration and Call
This function is already declared at GVL_GBL and being called  at [System](1_Management_Layer-System-GBL).

Usage of EtherCat Master AMS Net ID
Example:
```Pascal
```### Function Blocks
- [FB_EthercatMasterInfo](FB_EthercatMasterInfo-(POU)-GBL)

