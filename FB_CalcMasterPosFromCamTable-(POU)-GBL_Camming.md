
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL_Camming Library</a>
</div>

# FB_CalcMasterPosFromCamTable (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_Camming](GBL_Camming-library)

Source: [GBL_Camming/POUs/5_Auxiliary/NC functions/FB_CalcMasterPosFromCamTable.TcPOU](https://github.com/Gain-Automation-Technology/GBL_Camming/blob/main/GBL_Camming/POUs/5_Auxiliary/NC%20functions/FB_CalcMasterPosFromCamTable.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)
- [Outputs](#outputs)

## Class Diagram

```mermaid
classDiagram
    class FB_CalcMasterPosFromCamTable {
        +i_bStart : BOOL
        +i_bReadRequest : BOOL
        +i_fSlavePosition : LREAL
        +i_nCamId : MC_CAM_ID
        +i_fMasterModuloFactor : LREAL
        +i_fSlaveModuloFactor : LREAL
        +q_bDone : BOOL
        +q_bError : BOOL
        +q_bReadyForReadRequest : BOOL
        +q_fMasterPosition : LREAL
    }
```



## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bStart` |`BOOL`| `` |  |
| `i_bReadRequest` |`BOOL`| `` |  |
| `i_fSlavePosition` |`LREAL`| `` |  |
| `i_nCamId` |`MC_CAM_ID`| `` |  |
| `i_fMasterModuloFactor` |`LREAL`| `` |  |
| `i_fSlaveModuloFactor` |`LREAL`| `` |  |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bDone` |`BOOL`| `` |  |
| `q_bError` |`BOOL`| `` |  |
| `q_bReadyForReadRequest` |`BOOL`| `` |  |
| `q_fMasterPosition` |`LREAL`| `` |  |


