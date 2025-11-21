[Home](Home) · [POUs](POUs) · [GSBF_Camming](GSBF_Camming-library)

# FB_CalcMasterPosFromCamTable (FUNCTION_BLOCK)

Source: [GSBF_Camming/POUs/5_Auxiliary/NC%20functions/FB_CalcMasterPosFromCamTable.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Camming/blob/main/GSBF_Camming/POUs/5_Auxiliary/NC%20functions/FB_CalcMasterPosFromCamTable.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_bStart` | Input | `BOOL` | |  |
| `i_bReadRequest` | Input | `BOOL` | |  |
| `i_fSlavePosition` | Input | `LREAL` | |  |
| `i_nCamId` | Input | `MC_CAM_ID` | |  |
| `i_fMasterModuloFactor` | Input | `LREAL` | |  |
| `i_fSlaveModuloFactor` | Input | `LREAL` | |  |
| `q_bDone` | Output | `BOOL` | |  |
| `q_bError` | Output | `BOOL` | |  |
| `q_bReadyForReadRequest` | Output | `BOOL` | |  |
| `q_fMasterPosition` | Output | `LREAL` | |  |

## Description

Calculate the master position from the actual slave position and cam table.

## Declaration

```st
//Calculate the master position from the actual slave position and cam table.
FUNCTION_BLOCK FB_CalcMasterPosFromCamTable
VAR_INPUT
	i_bStart				: BOOL;
	i_bReadRequest			: BOOL;
	i_fSlavePosition		: LREAL;
	i_nCamId				: MC_CAM_ID;
	i_fMasterModuloFactor	: LREAL;
	i_fSlaveModuloFactor	: LREAL;
END_VAR
VAR_OUTPUT
	q_bDone					: BOOL;
	q_bError				: BOOL;
	q_bReadyForReadRequest	: BOOL;
	q_fMasterPosition		: LREAL;
END_VAR
VAR
	s_fbReadCamTable	: MC_ReadMotionFunctionValues;

	s_eStep				: E_CalcMasterPos := E_CalcMasterPos.SETUP_CAMTABLE;
	
	s_stCamTable		: MC_CAM_REF;
	s_afCamPoint		: ARRAY[0..501, 0..1] OF LREAL; //Readed points from CAM table [xx,0] = master position [xx,1] = slave postion
	
	s_nMasterIndexHigh	: INT;
	s_nMasterIndexLow	: INT;
	s_nMasterIndexMidle	: INT;
	s_nNewMasterIndex	: INT;
	
	s_fReqSlavePos		: LREAL;
	s_fSlavePosModulo	: LREAL;
	s_fSlavePosTurns	: LREAL;
	
	s_fMasterPos		: LREAL;
	
	s_nEscapeCounter	: INT;	//Escape counter repeat loop, just in case :)
	
	s_nIndex			: INT;
	
END_VAR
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

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbReadCamTable` | `MC_ReadMotionFunctionValues` | `` |  |
| `s_eStep` | [E_CalcMasterPos](E_CalcMasterPos-%28DUT%29-GSBF_Camming) | `E_CalcMasterPos.SETUP_CAMTABLE` |  |
| `s_stCamTable` | `MC_CAM_REF` | `` |  |
| `s_afCamPoint` | `ARRAY[0..501, 0..1] OF LREAL` | `` | Readed points from CAM table [xx,0] = master position [xx,1] = slave postion |
| `s_nMasterIndexHigh` | `INT` | `` |  |
| `s_nMasterIndexLow` | `INT` | `` |  |
| `s_nMasterIndexMidle` | `INT` | `` |  |
| `s_nNewMasterIndex` | `INT` | `` |  |
| `s_fReqSlavePos` | `LREAL` | `` |  |
| `s_fSlavePosModulo` | `LREAL` | `` |  |
| `s_fSlavePosTurns` | `LREAL` | `` |  |
| `s_fMasterPos` | `LREAL` | `` |  |
| `s_nEscapeCounter` | `INT` | `` | Escape counter repeat loop, just in case :) |
| `s_nIndex` | `INT` | `` |  |
