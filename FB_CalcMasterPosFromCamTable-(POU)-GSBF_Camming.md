
<div style="margin-bottom: 12px;">
	<a href="GSBF_Camming-library" style="text-decoration:none;">⬅️ Back to GSBF_Camming Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Camming](GSBF_Camming-library)

Source: [GSBF_Camming/POUs/5_Auxiliary/NC%20functions/FB_CalcMasterPosFromCamTable.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Camming/blob/main/GSBF_Camming/POUs/5_Auxiliary/NC%20functions/FB_CalcMasterPosFromCamTable.TcPOU)

# FB_CalcMasterPosFromCamTable (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Locals](#locals)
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


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_bReadRequest | Input | BOOL | FB_CalcMasterPosFromCamTable |  |
| i_bStart | Input | BOOL | FB_CalcMasterPosFromCamTable |  |
| i_fMasterModuloFactor | Input | LREAL | FB_CalcMasterPosFromCamTable |  |
| i_fSlaveModuloFactor | Input | LREAL | FB_CalcMasterPosFromCamTable |  |
| i_fSlavePosition | Input | LREAL | FB_CalcMasterPosFromCamTable |  |
| i_nCamId | Input | MC_CAM_ID | FB_CalcMasterPosFromCamTable |  |
| q_bDone | Output | BOOL | FB_CalcMasterPosFromCamTable |  |
| q_bError | Output | BOOL | FB_CalcMasterPosFromCamTable |  |
| q_bReadyForReadRequest | Output | BOOL | FB_CalcMasterPosFromCamTable |  |
| q_fMasterPosition | Output | LREAL | FB_CalcMasterPosFromCamTable |  |


## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_bStart` | `BOOL` |  |
| `i_bReadRequest` | `BOOL` |  |
| `i_fSlavePosition` | `LREAL` |  |
| `i_nCamId` | `MC_CAM_ID` |  |
| `i_fMasterModuloFactor` | `LREAL` |  |
| `i_fSlaveModuloFactor` | `LREAL` |  |

## Outputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_bDone` | `BOOL` |  |
| `q_bError` | `BOOL` |  |
| `q_bReadyForReadRequest` | `BOOL` |  |
| `q_fMasterPosition` | `LREAL` |  |


## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_fbReadCamTable` | `MC_ReadMotionFunctionValues` |  |
| `s_eStep` | [E_CalcMasterPos](E_CalcMasterPos-%28DUT%29-GSBF_Camming) |  |
| `s_stCamTable` | `MC_CAM_REF` |  |
| `s_afCamPoint` | `ARRAY[0..501, 0..1] OF LREAL` | Readed points from CAM table [xx,0] = master position [xx,1] = slave postion |
| `s_nMasterIndexHigh` | `INT` |  |
| `s_nMasterIndexLow` | `INT` |  |
| `s_nMasterIndexMidle` | `INT` |  |
| `s_nNewMasterIndex` | `INT` |  |
| `s_fReqSlavePos` | `LREAL` |  |
| `s_fSlavePosModulo` | `LREAL` |  |
| `s_fSlavePosTurns` | `LREAL` |  |
| `s_fMasterPos` | `LREAL` |  |
| `s_nEscapeCounter` | `INT` | Escape counter repeat loop, just in case :) |
| `s_nIndex` | `INT` |  |



