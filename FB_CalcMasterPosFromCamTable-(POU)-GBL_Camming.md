
<div style="margin-bottom: 12px;">
	<a href="GBL_Camming-library" style="text-decoration:none;">⬅️ Back to GBL_Camming Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL_Camming](GBL_Camming-library)

Source: [GBL_Camming/POUs/5_Auxiliary/NC%20functions/FB_CalcMasterPosFromCamTable.TcPOU](https://github.com/Gain-Automation-Technology/GBL_Camming/blob/main/GBL_Camming/POUs/5_Auxiliary/NC%20functions/FB_CalcMasterPosFromCamTable.TcPOU)

# FB_CalcMasterPosFromCamTable (FUNCTION_BLOCK)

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
        +s_fbReadCamTable : MC_ReadMotionFunctionValues
        +s_eStep : E_CalcMasterPos
        +s_stCamTable : MC_CAM_REF
        +s_afCamPoint : ARRAY[0..501, 0..1] OF LREAL
        +s_nMasterIndexHigh : INT
        +s_nMasterIndexLow : INT
        +s_nMasterIndexMidle : INT
        +s_nNewMasterIndex : INT
        +s_fReqSlavePos : LREAL
        +s_fSlavePosModulo : LREAL
        +s_fSlavePosTurns : LREAL
        +s_fMasterPos : LREAL
        +s_nEscapeCounter : INT
        +s_nIndex : INT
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



