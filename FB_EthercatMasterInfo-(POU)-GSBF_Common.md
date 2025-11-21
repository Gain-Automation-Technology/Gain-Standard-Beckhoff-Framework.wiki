[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_EthercatMasterInfo (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_MasterInfo/FB_EthercatMasterInfo.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Ethercat/EtherCat_MasterInfo/FB_EthercatMasterInfo.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `q_sAmsNetId` | Output | `T_AmsNetId` | | AMS net ID of the Ethercat Master |
| `q_nDeviceId` | Output | `UINT` | | Device ID of the Ethercat Master |
| `q_nCfgSlaveCount` | Output | `UINT` | | Number of configured slaves at the Ethercat Master |

## Description

FB to get information/Diagnostics about an Ethercat master device
Link the EtherCAT Master Diagnosis inputs to the infodata at the hardware device

## Declaration

```st
(* FB to get information/Diagnostics about an Ethercat master device
Link the EtherCAT Master Diagnosis inputs to the infodata at the hardware device  *)
FUNCTION_BLOCK FB_EthercatMasterInfo
VAR_INPUT
END_VAR
VAR_OUTPUT
	q_sAmsNetId				: T_AmsNetId;	// AMS net ID of the Ethercat Master
	q_nDeviceId				: UINT;			// Device ID of the Ethercat Master
	q_nCfgSlaveCount		: UINT;			// Number of configured slaves at the Ethercat Master
END_VAR
VAR
(*  EtherCAT Master Diagnosis inputs from hardware *)
	I_sEcMasterAmsNetId AT %I*		: T_AmsNetIdArr;
	I_nEcMasterDeviceId AT %I*		: UINT;
	I_nEcMasterCfgSlaveCount AT %I*	: UINT;
END_VAR
```

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_sAmsNetId` | `T_AmsNetId` | `` | AMS net ID of the Ethercat Master |
| `q_nDeviceId` | `UINT` | `` | Device ID of the Ethercat Master |
| `q_nCfgSlaveCount` | `UINT` | `` | Number of configured slaves at the Ethercat Master |
