[Home](Home) · [POUs](POUs) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Environment/FB_XTS_Environment.TcPOU](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Environment/FB_XTS_Environment.TcPOU)

# FB_XTS_Environment (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_XTS_Environment EXTENDS FB_Base
VAR_INPUT
	i_bReqEnable					: BOOL := FALSE;			// Request to enable the module. When not enabled then all actions and alarms are disabled.
	i_bReqReset						: BOOL;						// Request reset of all alarms.
	i_itfAlarmCollector_Parent		: ITF_AlarmCollector_Connector;	// Interface of the parent alarm collector
	i_stConfig						: ST_FB_XTS_Environment_Config;	// Reference to configuration/settings of CM_Encoder 
END_VAR
VAR_OUTPUT
	// Alarm control
	q_stStaAlarms_CollectedAction	: ST_AlarmCollector_ActionStates;	// Collected state of alarm handlers and child alarm collectors
END_VAR
VAR

	// Alarm control
	s_fbAlarmCollector							: FB_AlarmCollector;	
	s_fbAlmMoverDetectionFailed 				: FB_AlarmHandler;
	s_fbAlmNotAllMoverPositionsValid	 		: FB_AlarmHandler;
	s_fbAlmExpectedAndDetectedMoversNotEqual 	: FB_AlarmHandler;
	s_fbAlmDCLinkVoltageNotOk				 	: FB_AlarmHandler;
	s_fbAlmDriveStatus						 	: FB_AlarmHandler;

	// FB' s
	s_fbXTSEnvironment						: FB_TcIoXtsEnvironment; // Needed for XTS Processing Unit - XTS diag and visu
		
	// Information XTS
	s_arrDCLinkVoltageModule	: 	ARRAY[0..s_nMaxNrOfModules] OF UINT;	// actual DC link voltage of XTS module from COE update
	s_arrAux24VoltageModule		: 	ARRAY[0..s_nMaxNrOfModules] OF UINT;	// actual aux 24 voltage of XTS module from COE update
	s_arrDeviceInfoModule		: 	ARRAY[0..s_nMaxNrOfModules] OF UDINT;	// device info of XTS module from COE update
	s_arrDiagDataModule			: 	ARRAY[0..s_nMaxNrOfModules] OF ST_AT2xxxDiagData;		// device info of XTS module from COE update
	
	// Local variables
	s_bStaError  		: BOOL;
	s_bEnvironmentReady	: BOOL;
	s_nNrOfModules 		: DINT;
	
	s_fTrackLenght	: LREAL;
	s_nModuleLoop	: UINT;
	s_bPowerOK		: BOOL;
	s_bIsInitialized : BOOL;
	s_bStaAllPositionsValid : BOOL;
END_VAR
VAR CONSTANT
	s_nMaxNrOfModules : DINT := 100;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqEnable` | `BOOL` | `FALSE` | Request to enable the module. When not enabled then all actions and alarms are disabled. |
| `i_bReqReset` | `BOOL` | `` | Request reset of all alarms. |
| `i_itfAlarmCollector_Parent` | `ITF_AlarmCollector_Connector` | `` | Interface of the parent alarm collector |
| `i_stConfig` | [ST_FB_XTS_Environment_Config](ST_FB_XTS_Environment_Config-%28DUT%29-GBL_XTS) | `` | Reference to configuration/settings of CM_Encoder |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_stStaAlarms_CollectedAction` | `ST_AlarmCollector_ActionStates` | `` | Collected state of alarm handlers and child alarm collectors |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbAlarmCollector` | `FB_AlarmCollector` | `` | Alarm control |
| `s_fbAlmMoverDetectionFailed` | `FB_AlarmHandler` | `` |  |
| `s_fbAlmNotAllMoverPositionsValid` | `FB_AlarmHandler` | `` |  |
| `s_fbAlmExpectedAndDetectedMoversNotEqual` | `FB_AlarmHandler` | `` |  |
| `s_fbAlmDCLinkVoltageNotOk` | `FB_AlarmHandler` | `` |  |
| `s_fbAlmDriveStatus` | `FB_AlarmHandler` | `` |  |
| `s_fbXTSEnvironment` | `FB_TcIoXtsEnvironment` | `` | Needed for XTS Processing Unit - XTS diag and visu |
| `s_arrDCLinkVoltageModule` | `ARRAY[0..s_nMaxNrOfModules] OF UINT` | `` | actual DC link voltage of XTS module from COE update |
| `s_arrAux24VoltageModule` | `ARRAY[0..s_nMaxNrOfModules] OF UINT` | `` | actual aux 24 voltage of XTS module from COE update |
| `s_arrDeviceInfoModule` | `ARRAY[0..s_nMaxNrOfModules] OF UDINT` | `` | device info of XTS module from COE update |
| `s_arrDiagDataModule` | `ARRAY[0..s_nMaxNrOfModules] OF ST_AT2xxxDiagData` | `` | device info of XTS module from COE update |
| `s_bStaError` | `BOOL` | `` | Local variables |
| `s_bEnvironmentReady` | `BOOL` | `` |  |
| `s_nNrOfModules` | `DINT` | `` |  |
| `s_fTrackLenght` | `LREAL` | `` |  |
| `s_nModuleLoop` | `UINT` | `` |  |
| `s_bPowerOK` | `BOOL` | `` |  |
| `s_bIsInitialized` | `BOOL` | `` |  |
| `s_bStaAllPositionsValid` | `BOOL` | `` |  |
| `s_nMaxNrOfModules` | `DINT` | `100` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Alarms` | `` |
| `_m_Init` | `` |
| `m_DetectAllPositionsMovers` | `BOOL` |
| `m_Main` | `` |
| `m_MoverIdDetection` | `BOOL` |
| `m_Utilities` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bEnvironmentReady` | `= 'call'}` |
| `p_bStaIsInitialized` | `` |
| `p_fStaTrackLenght` | `= 'call'}` |
| `p_itfSourceInfo` | `` |
