[Home](Home) · [POUs](POUs) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Manager/FB_XTS_Manager.TcPOU](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Manager/FB_XTS_Manager.TcPOU)

# FB_XTS_Manager (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_XTS_Manager EXTENDS FB_Base IMPLEMENTS ITF_XTS_Manager
VAR_INPUT;
	i_fGapBetweenMovers			: LREAL;
	i_itfXtsEnvironment 		: ITF_XTS_Environment;
	i_bXtsTrackReadyForControl 	: BOOL;
END_VAR
VAR_OUTPUT
END_VAR
VAR
	s_arrStations 	: ARRAY [1..Param_XTS.s_nMaxNrOfStations] OF ITF_XTS_Station_Base;
	s_arrMovers 	: ARRAY [1..Param_XTS.s_nMaxNrOfMovers] OF ITF_CM_XTS_Mover; 
	s_arrMoverBusy 	: ARRAY [1..Param_XTS.s_nMaxNrOfMovers] OF BOOL; 
	


	s_nActNumberOfStations 	: INT;
	s_nActNumberOfMovers 	: INT;
	
	s_nStationLoop 			: INT;
	s_nMoverLoop 			: INT;

END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_fGapBetweenMovers` | `LREAL` | `` |  |
| `i_itfXtsEnvironment` | `ITF_XTS_Environment` | `` |  |
| `i_bXtsTrackReadyForControl` | `BOOL` | `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_arrStations` | `ARRAY [1..Param_XTS.s_nMaxNrOfStations] OF ITF_XTS_Station_Base` | `` |  |
| `s_arrMovers` | `ARRAY [1..Param_XTS.s_nMaxNrOfMovers] OF ITF_CM_XTS_Mover` | `` |  |
| `s_arrMoverBusy` | `ARRAY [1..Param_XTS.s_nMaxNrOfMovers] OF BOOL` | `` |  |
| `s_nActNumberOfStations` | `INT` | `` |  |
| `s_nActNumberOfMovers` | `INT` | `` |  |
| `s_nStationLoop` | `INT` | `` |  |
| `s_nMoverLoop` | `INT` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_AddMover` | `BOOL` |
| `m_AddStation` | `BOOL` |
| `m_CheckMoverPassStation` | `BOOL` |
| `m_ClearMoverFromStation` | `BOOL` |
| `m_GetMoverDestination` | `INT` |
| `m_GetMoverHasJob` | `BOOL` |
| `m_GetMoverITF` | `ITF_CM_XTS_Mover` |
| `m_GetMoversOnTheGo` | `BOOL` |
| `m_GetMoverStationNumber` | `INT` |
| `m_GetMoverStatus` | `E_CM_XTS_Mover_Status` |
| `m_GetStationArrayIndex` | `BOOL` |
| `m_GetStationBasePosition` | `LREAL` |
| `m_GetStationEnabled` | `BOOL` |
| `m_GetStationItf` | `ITF_XTS_Station_Base` |
| `m_GetStationMoverNr` | `INT` |
| `m_GetStationNoMovers` | `BOOL` |
| `m_GetStationNumber` | `INT` |
| `m_GetStationStatus` | `E_XTS_StationStatus` |
| `m_Main` | `` |
| `m_SetMoverArrivedAtStation` | `` |
| `m_SetMoverAtStationToNextDestination` | `BOOL` |
| `m_SetMoverNewDestination` | `BOOL` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_fGapBetweenMovers` | `LREAL` |
| `p_fTrackLenght` | `LREAL` |
| `p_nStaNumberOfMovers` | `INT` |
| `p_nStaNumberOfStations` | `INT` |
