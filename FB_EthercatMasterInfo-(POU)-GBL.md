[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/EtherCat_MasterInfo/FB_EthercatMasterInfo.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Ethercat/EtherCat_MasterInfo/FB_EthercatMasterInfo.TcPOU)

# FB_EthercatMasterInfo (FUNCTION_BLOCK)

## Class Diagram

```mermaid
classDiagram
    class FB_EthercatMasterInfo {
        +q_sAmsNetId
        +q_nDeviceId
        +q_nCfgSlaveCount
    }
```

## Total Members Overview

| Name | Type | Member Type | Description |
| ---- | ---- | ----------- | ----------- |
| `q_sAmsNetId` |`T_AmsNetId`| Output | AMS net ID of the Ethercat Master |
| `q_nDeviceId` |`UINT`| Output | Device ID of the Ethercat Master |
| `q_nCfgSlaveCount` |`UINT`| Output | Number of configured slaves at the Ethercat Master |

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
