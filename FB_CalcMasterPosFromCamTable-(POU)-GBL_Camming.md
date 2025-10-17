[Home](Home) · [POUs](POUs) · [GBL_Camming](GBL_Camming-library)

Source: [GBL_Camming/POUs/5_Auxiliary/NC functions/FB_CalcMasterPosFromCamTable.TcPOU](https://github.com/Gain-Automation-Technology/GBL_Camming/blob/main/GBL_Camming/POUs/5_Auxiliary/NC%20functions/FB_CalcMasterPosFromCamTable.TcPOU)

# FB_CalcMasterPosFromCamTable (FUNCTION_BLOCK)

## Class Diagram

```mermaid
classDiagram
    class FB_CalcMasterPosFromCamTable {
        +i_bStart
        +i_bReadRequest
        +i_fSlavePosition
        +i_nCamId
        +i_fMasterModuloFactor
        +i_fSlaveModuloFactor
        +q_bDone
        +q_bError
        +q_bReadyForReadRequest
        +q_fMasterPosition
    }
```

## Total Members Overview

| Name | Type | Member Type | Description |
| ---- | ---- | ----------- | ----------- |
| `i_bStart` |`BOOL`| Input |  |
| `i_bReadRequest` |`BOOL`| Input |  |
| `i_fSlavePosition` |`LREAL`| Input |  |
| `i_nCamId` |`MC_CAM_ID`| Input |  |
| `i_fMasterModuloFactor` |`LREAL`| Input |  |
| `i_fSlaveModuloFactor` |`LREAL`| Input |  |
| `q_bDone` |`BOOL`| Output |  |
| `q_bError` |`BOOL`| Output |  |
| `q_bReadyForReadRequest` |`BOOL`| Output |  |
| `q_fMasterPosition` |`LREAL`| Output |  |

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
| `s_eStep` | [E_CalcMasterPos](E_CalcMasterPos-%28DUT%29-GBL_Camming) | `E_CalcMasterPos.SETUP_CAMTABLE` |  |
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
