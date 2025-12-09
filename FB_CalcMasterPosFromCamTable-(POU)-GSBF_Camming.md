
<div style="margin-bottom: 12px;">
	<a href="GSBF_Camming-library" style="text-decoration:none;">⬅️ Back to GSBF_Camming Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Camming](GSBF_Camming-library)

Source: [GSBF_Camming/POUs/5_Auxiliary/NC%20functions/FB_CalcMasterPosFromCamTable.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Camming/blob/main/GSBF_Camming/POUs/5_Auxiliary/NC%20functions/FB_CalcMasterPosFromCamTable.TcPOU)


# FB_CalcMasterPosFromCamTable (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)

Calculate the master position from the actual slave position and cam table.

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
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bStart` | `BOOL` |  |  |
| `i_bReadRequest` | `BOOL` |  |  |
| `i_fSlavePosition` | `LREAL` |  |  |
| `i_nCamId` | `MC_CAM_ID` |  |  |
| `i_fMasterModuloFactor` | `LREAL` |  |  |
| `i_fSlaveModuloFactor` | `LREAL` |  |  |




## Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_bDone` | `BOOL` |  |  |
| `q_bError` | `BOOL` |  |  |
| `q_bReadyForReadRequest` | `BOOL` |  |  |
| `q_fMasterPosition` | `LREAL` |  |  |






