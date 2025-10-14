[Home](Home) · [POUs](POUs) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Station/FB_XTS_Station_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Station/FB_XTS_Station_Base.TcPOU)

# FB_XTS_Station_Base (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_XTS_Station_Base EXTENDS FB_Base IMPLEMENTS ITF_FB_XTS_Station_Base
VAR_INPUT
	/// Reference to configuration of ST_CM_MotionGroup_Base_Config
	i_rstConfig				: REFERENCE TO ST_FB_XTS_Station_Base_Config;
	
	i_itfTransportManager 	: ITF_FB_XTS_Manager;
	i_bStaMotionAllowed 	: BOOL;
END_VAR
VAR_OUTPUT
END_VAR
VAR
	s_itfMover : ITF_CM_XTS_MoverStation;

	// Movers on the way to this station 	
	s_arrMoversOnTheGo 	: ARRAY [1..XTS_Param.s_nMaxNrOfMovers] OF ITF_CM_XTS_MoverStation; 
	s_nNumberOfMoversOnTheWay : INT := 0;
	s_nMoverLoop : INT;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_rstConfig` | `REFERENCE TO ST_FB_XTS_Station_Base_Config` | `` | / Reference to configuration of ST_CM_MotionGroup_Base_Config |
| `i_itfTransportManager` | `ITF_FB_XTS_Manager` | `` |  |
| `i_bStaMotionAllowed` | `BOOL` | `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfMover` | `ITF_CM_XTS_MoverStation` | `` |  |
| `s_arrMoversOnTheGo` | `ARRAY [1..XTS_Param.s_nMaxNrOfMovers] OF ITF_CM_XTS_MoverStation` | `` | Movers on the way to this station |
| `s_nNumberOfMoversOnTheWay` | `INT` | `0` |  |
| `s_nMoverLoop` | `INT` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Init` | `` |
| `m_AddMoverOnTheWay` | `BOOL` |
| `m_AddMoverToStation` | `BOOL` |
| `m_ClearMoverFromStationDestination` | `BOOL` |
| `m_GetMoversOnTheGo` | `ARRAY [1..XTS_Param.s_nMaxNrOfMovers] OF ITF_CM_XTS_MoverStation;` |
| `m_Main` | `` |
| `m_SetStationBusy` | `BOOL` |
| `m_SetStationDone` | `BOOL` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bMoverAtStation` | `= 'call'}` |
| `p_bStaMotionAllowed` | `= 'call'}` |
| `p_eMoverStatus` | `= 'call'}` |
| `p_nMoverNr` | `= 'call'}` |
| `p_nNumberOfMoverOnTheGo` | `= 'call'}` |
| `p_nStationNr` | `= 'call'}` |
| `p_rstConfig` | `REFERENCE TO ST_FB_XTS_Station_Base_Config` |
