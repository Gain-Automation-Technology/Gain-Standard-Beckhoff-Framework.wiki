[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/EtherCat_Master/FB_EtherCat_Master.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Ethercat/EtherCat_Master/FB_EtherCat_Master.TcPOU)

# FB_EtherCat_Master (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_EtherCat_Master
VAR_INPUT
	i_bReqEnable		: BOOL;				//	Enable modules and alarms
	i_stConfig			: ST_ECAT_Master_Config;
	i_itfAlarmCollector	: ITF_AlarmCollector_Connector;
END_VAR
VAR_IN_OUT
	iq_astExcludedSlaveAddresses: ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm;
END_VAR
VAR_OUTPUT 
	q_bStaNetworkOk		: BOOL;				//	Network is Ok
	q_sEcMasterNetId	: T_AmsNetId;		// AMS NetId
END_VAR
VAR
	s_bInit				: BOOL := TRUE;		//	init block 
	s_nResetStep		: INT := 0;			//	reset step ECatMaster
	s_bNetworkOk		: BOOL;
	s_tonNetWorkOk		: TON;
	s_nIndex			: INT;

	s_fbSourceInfo			: fb_TcSourceInfo;
// Hmi var 

// 	User Interface 

// Devices 
	s_fbECatMasterReset		: IOF_DeviceReset;
	s_fbAlmECatMaster		: FB_AlarmHandler;		// Ethercat master error
	s_fbAlmECatSlaveDiag	: ARRAY[0..3] OF FB_AlarmHandler;	// Ethercat slave error 
	s_tofDisableAlarms		: TOF;
	
	/// ******************* EtherCAT Frame ***************************** 
	s_fbEtherCATFrameDiag		: ARRAY[0..GVL_Network.g_nLASTETHERCATFRAMESTATE] OF FB_EtherCat_FrameDiag;
	I_wFrmXWcState 		AT %I*	: ARRAY[0..GVL_Network.g_nLASTETHERCATFRAMESTATE] OF WORD;		// link to task related ethercat frame state FrmXWcState
	s_bFrameWcStateOK			: ARRAY[0..GVL_Network.g_nLASTETHERCATFRAMESTATE] OF BOOL;
	s_wReqZeroMask				: ARRAY[0..GVL_Network.g_nLASTETHERCATFRAMESTATE] OF WORD;		// clear bit to ignore datagram error
	s_nFrameIndex				: INT;
	s_bAllFrameWcStatesOK		: BOOL;
	
	// ******************* EtherCAT Diag ***************************** 
	s_fbEtherCATDiag			: FB_EtherCat_Diag;
	s_bEtherCATOK				: BOOL;
	s_bFrameWcStateError		: BOOL;
	s_bSlaveCountError			: BOOL;
	s_bMasterDevStateError		: BOOL;
	s_stMasterDevState			: ST_ECAT_MasterDevState;
	s_bBusy						: BOOL;
	s_bError					: BOOL;
	s_nErrorID					: UDINT;
	 
	I_nEcMasterDeviceId 		AT %I*	: UINT;	// cyclic variables from EtherCAT Master
	I_nEcMasterSlaveCount 		AT %I*	: UINT;
	I_nEcMasterDevState 		AT %I*	: UINT;
	I_sEcMasterNetId 			AT %I*	: T_AmsNetIdArr;
	I_nEcMasterSlaveCountCfg 	AT %I*	: UINT;
	I_nEcMasterChangeCount 		AT %I*	: UINT;
	s_sEcMasterNetId					: T_AmsNetId;
	s_arrExcludedSlaveAddresses			: ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm;	// general variables 
	s_arrDiagSlaveInfo					: ARRAY[0..3] OF ST_ECAT_SlaveStateInfo;
	s_arrDiagSlaveInfoScanned			: ARRAY[0..3] OF ST_ECAT_SlaveStateInfoScanned;
	s_nEtherCatResetErrors				: UDINT;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqEnable` | `BOOL` | `` | Enable modules and alarms |
| `i_stConfig` | [ST_ECAT_Master_Config](ST_ECAT_Master_Config-%28DUT%29-GBL) | `` |  |
| `i_itfAlarmCollector` | `ITF_AlarmCollector_Connector` | `` |  |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaNetworkOk` | `BOOL` | `` | Network is Ok |
| `q_sEcMasterNetId` | `T_AmsNetId` | `` | AMS NetId |

## InOuts

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `iq_astExcludedSlaveAddresses` | `ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm` | `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bInit` | `BOOL` | `TRUE` | init block |
| `s_nResetStep` | `INT` | `0` | reset step ECatMaster |
| `s_bNetworkOk` | `BOOL` | `` |  |
| `s_tonNetWorkOk` | `TON` | `` |  |
| `s_nIndex` | `INT` | `` |  |
| `s_fbSourceInfo` | `fb_TcSourceInfo` | `` |  |
| `s_fbECatMasterReset` | `IOF_DeviceReset` | `` | Devices |
| `s_fbAlmECatMaster` | `FB_AlarmHandler` | `` | Ethercat master error |
| `s_fbAlmECatSlaveDiag` | `ARRAY[0..3] OF FB_AlarmHandler` | `` | Ethercat slave error |
| `s_tofDisableAlarms` | `TOF` | `` |  |
| `s_fbEtherCATFrameDiag` | `ARRAY[0..GVL_Network.g_nLASTETHERCATFRAMESTATE] OF FB_EtherCat_FrameDiag` | `` | / ******************* EtherCAT Frame ***************************** |
| `s_bFrameWcStateOK` | `ARRAY[0..GVL_Network.g_nLASTETHERCATFRAMESTATE] OF BOOL` | `` |  |
| `s_wReqZeroMask` | `ARRAY[0..GVL_Network.g_nLASTETHERCATFRAMESTATE] OF WORD` | `` | clear bit to ignore datagram error |
| `s_nFrameIndex` | `INT` | `` |  |
| `s_bAllFrameWcStatesOK` | `BOOL` | `` |  |
| `s_fbEtherCATDiag` | `FB_EtherCat_Diag` | `` | ******************* EtherCAT Diag ***************************** |
| `s_bEtherCATOK` | `BOOL` | `` |  |
| `s_bFrameWcStateError` | `BOOL` | `` |  |
| `s_bSlaveCountError` | `BOOL` | `` |  |
| `s_bMasterDevStateError` | `BOOL` | `` |  |
| `s_stMasterDevState` | [ST_ECAT_MasterDevState](ST_ECAT_MasterDevState-%28DUT%29-GBL) | `` |  |
| `s_bBusy` | `BOOL` | `` |  |
| `s_bError` | `BOOL` | `` |  |
| `s_nErrorID` | `UDINT` | `` |  |
| `s_sEcMasterNetId` | `T_AmsNetId` | `` |  |
| `s_arrExcludedSlaveAddresses` | `ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm` | `` | general variables |
| `s_arrDiagSlaveInfo` | `ARRAY[0..3] OF ST_ECAT_SlaveStateInfo` | `` |  |
| `s_arrDiagSlaveInfoScanned` | `ARRAY[0..3] OF ST_ECAT_SlaveStateInfoScanned` | `` |  |
| `s_nEtherCatResetErrors` | `UDINT` | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_Alarms` | `` |
| `_m_Init` | `` |
| `_m_MainDiag` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfSourceInfo` | `` |
