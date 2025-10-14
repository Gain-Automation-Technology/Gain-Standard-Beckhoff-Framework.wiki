# FB_CalcMasterPosFromCamTable (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_Camming](GBL_Camming-library)

Source: [GBL_Camming/POUs/5_Auxiliary/NC functions/FB_CalcMasterPosFromCamTable.TcPOU](https://github.com/Gain-Automation-Technology/GBL_Camming/blob/main/GBL_Camming/POUs/5_Auxiliary/NC functions/FB_CalcMasterPosFromCamTable.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Locals](#locals)

## Class Diagram

```mermaid
classDiagram
    class FB_CalcMasterPosFromCamTable {
        +i_bStart: BOOL
        +i_bReadRequest: BOOL
        +i_fSlavePosition: LREAL
        +i_nCamId: MC_CAM_ID
        +i_fMasterModuloFactor: LREAL
        +i_fSlaveModuloFactor: LREAL
        +q_bDone: BOOL
        +q_bError: BOOL
        +q_bReadyForReadRequest: BOOL
        +q_fMasterPosition: LREAL
    }
```


## Related Components

This POU uses the following components:- `E_CalcMasterPos`- `MC_CAM_ID`- `MC_CAM_REF`- `MC_ReadMotionFunctionValues`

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

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbReadCamTable` |`MC_ReadMotionFunctionValues`| `` |  |
| `s_eStep` |[E_CalcMasterPos](E_CalcMasterPos-%28DUT%29-GBL_Camming)| `E_CalcMasterPos.SETUP_CAMTABLE` |  |
| `s_stCamTable` |`MC_CAM_REF`| `` |  |
| `s_afCamPoint` |`ARRAY[0..501, 0..1] OF LREAL`| `` | Readed points from CAM table [xx,0] = master position [xx,1] = slave postion |
| `s_nMasterIndexHigh` |`INT`| `` |  |
| `s_nMasterIndexLow` |`INT`| `` |  |
| `s_nMasterIndexMidle` |`INT`| `` |  |
| `s_nNewMasterIndex` |`INT`| `` |  |
| `s_fReqSlavePos` |`LREAL`| `` |  |
| `s_fSlavePosModulo` |`LREAL`| `` |  |
| `s_fSlavePosTurns` |`LREAL`| `` |  |
| `s_fMasterPos` |`LREAL`| `` |  |
| `s_nEscapeCounter` |`INT`| `` | Escape counter repeat loop, just in case :) |
| `s_nIndex` |`INT`| `` |  |


