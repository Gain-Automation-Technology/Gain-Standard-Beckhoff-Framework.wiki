

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL_Camming-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL_Camming Library</a>
	<a href="POUs-GBL_Camming.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL_Camming)</a>
</div>

# FB_CalcMasterPosFromCamTable (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_Camming](GBL_Camming-library)

Source: [GBL_Camming/POUs/5_Auxiliary/NC functions/FB_CalcMasterPosFromCamTable.TcPOU](GBL_Camming/POUs/5_Auxiliary/NC%20functions/FB_CalcMasterPosFromCamTable.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)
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
| `i_bStart` | `BOOL` | `` |  |
| `i_bReadRequest` | `BOOL` | `` |  |
| `i_fSlavePosition` | `LREAL` | `` |  |
| `i_nCamId` | `MC_CAM_ID` | `` |  |
| `i_fMasterModuloFactor` | `LREAL` | `` |  |
| `i_fSlaveModuloFactor` | `LREAL` | `` |  |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bDone` | `BOOL` | `` |  |
| `q_bError` | `BOOL` | `` |  |
| `q_bReadyForReadRequest` | `BOOL` | `` |  |
| `q_fMasterPosition` | `LREAL` | `` |  |



