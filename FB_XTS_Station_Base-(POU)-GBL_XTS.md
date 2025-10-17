[Home](Home) · [POUs](POUs) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Station/FB_XTS_Station_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Station/FB_XTS_Station_Base.TcPOU)

# FB_XTS_Station_Base (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_XTS_Station_Base EXTENDS FB_Base IMPLEMENTS ITF_XTS_Station_Base
VAR_INPUT
	/// Reference to configuration of ST_CM_MotionGroup_Base_Config
	i_stConfig			: ST_FB_XTS_Station_Base_Config;
	
	i_bEnableStation 	: BOOL;
	
	i_itfXtsManager 	: ITF_XTS_Manager;
	i_bStaMotionAllowed : BOOL;
END_VAR
VAR_OUTPUT
END_VAR
VAR
	s_itfMover : ITF_CM_XTS_MoverStation;

	// Movers on the way to this station. 	
	s_arrMoversOnTheGo 				: ARRAY [1..Param_XTS.s_nMaxNrOfMovers] OF ITF_CM_XTS_MoverStation; 
	s_arrMoverNumbersOnTheGo 		: ARRAY [1..Param_XTS.s_nMaxNrOfMovers] OF INT; 
	s_nNumberOfMoversOnTheWay 		: INT := 0;
	s_nMoverLoop 					: INT;
	s_fCmdMoverPosition				: LREAL; // 
	s_bStaTrackReady				: BOOL;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_stConfig` | [ST_FB_XTS_Station_Base_Config](ST_FB_XTS_Station_Base_Config-%28DUT%29-GBL_XTS) | `` | / Reference to configuration of ST_CM_MotionGroup_Base_Config |
| `i_bEnableStation` | `BOOL` | `` |  |
| `i_itfXtsManager` | `ITF_XTS_Manager` | `` |  |
| `i_bStaMotionAllowed` | `BOOL` | `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfMover` | `ITF_CM_XTS_MoverStation` | `` |  |
| `s_arrMoversOnTheGo` | `ARRAY [1..Param_XTS.s_nMaxNrOfMovers] OF ITF_CM_XTS_MoverStation` | `` | Movers on the way to this station. |
| `s_arrMoverNumbersOnTheGo` | `ARRAY [1..Param_XTS.s_nMaxNrOfMovers] OF INT` | `` |  |
| `s_nNumberOfMoversOnTheWay` | `INT` | `0` |  |
| `s_nMoverLoop` | `INT` | `` |  |
| `s_fCmdMoverPosition` | `LREAL` | `` |  |
| `s_bStaTrackReady` | `BOOL` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Init` | `` |
| `m_AddMoverOnTheWay` | `BOOL` |
| `m_AddMoverToStation` | `BOOL` |
| `m_ClearMoverFromStation` | `BOOL` |
| `m_GetMoversOnTheGo` | `ARRAY [1..Param_XTS.s_nMaxNrOfMovers] OF ITF_CM_XTS_MoverStation;` |
| `m_Main` | `` |
| `m_SetStationBusy` | `BOOL` |
| `m_SetStationDone` | `BOOL` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_arrMoversNumberOnTheGo` | `ARRAY [1..Param_XTS.s_nMaxNrOfMovers] OF INT;` |
| `p_bMoverAtStation` | `= 'call'}` |
| `p_bStaMotionAllowed` | `= 'call'}` |
| `p_bStaStationEnabled` | `= 'call'}` |
| `p_bStaTrackReady` | `= 'call'}` |
| `p_eMoverStatus` | `= 'call'}` |
| `p_eStationStatus` | `= 'call'}` |
| `p_fCmdPositionMover` | `LREAL` |
| `p_nMoverNr` | `= 'call'}` |
| `p_nNumberOfMoverOnTheGo` | `= 'call'}` |
| `p_nStationNr` | `= 'call'}` |
| `p_rstConfig` | `REFERENCE TO ST_FB_XTS_Station_Base_Config` |
