[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/EtherCat_DisableSlaveAlarm/FB_EtherCat_DisableSlaveAlarm.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Ethercat/EtherCat_DisableSlaveAlarm/FB_EtherCat_DisableSlaveAlarm.TcPOU)

# FB_EtherCat_DisableSlaveAlarm (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_EtherCat_DisableSlaveAlarm
VAR_INPUT
	i_bReqReset			: BOOL;			// Reset from AlarmManager
	i_sEcMasterNetID	: T_AmsNetId;	// AmsNetId of the EtherCat master
	i_nECAddr			: UINT;			// EtherCAT Slave Address
	i_bDisableAlarm		: BOOL;			// Disable alarms of the EtherCat slave
END_VAR
VAR_IN_OUT
	//	Array of excluded alarms	
	iq_astExcludedSlaveAddresses: ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm;
END_VAR
VAR
	s_fbGetSlaveState	: FB_EcGetSlaveState;
	s_fbSetSlaveState	: FB_EcSetSlaveState;
	s_bDisableAlarmOld	: BOOL;		// Previous state of i_bDisableAlarm
	s_bDisableAlarmOsf	: BOOL;		// One Shot Falling of i_bDisableAlarm
	s_bEnableAlarm		: BOOL;	
	s_nIndex			: DINT;		//	index
	s_eStatechange		: E_ECAT_StateChange;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqReset` | `BOOL` | `` | Reset from AlarmManager |
| `i_sEcMasterNetID` | `T_AmsNetId` | `` | AmsNetId of the EtherCat master |
| `i_nECAddr` | `UINT` | `` | EtherCAT Slave Address |
| `i_bDisableAlarm` | `BOOL` | `` | Disable alarms of the EtherCat slave |

## InOuts

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `iq_astExcludedSlaveAddresses` | `ARRAY[0..GVL_Network.g_nSLAVEADDR_ARR_SIZE] OF ST_ECAT_ExcludeSlaveAlarm` | `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_fbGetSlaveState` | `FB_EcGetSlaveState` | `` |  |
| `s_fbSetSlaveState` | `FB_EcSetSlaveState` | `` |  |
| `s_bDisableAlarmOld` | `BOOL` | `` | Previous state of i_bDisableAlarm |
| `s_bDisableAlarmOsf` | `BOOL` | `` | One Shot Falling of i_bDisableAlarm |
| `s_bEnableAlarm` | `BOOL` | `` |  |
| `s_nIndex` | `DINT` | `` | index |
| `s_eStatechange` | [E_ECAT_StateChange](E_ECAT_StateChange-%28DUT%29-GBL) | `` |  |

## Methods

| Name | Returns |
| ---- | ------- |
| `_m_DisableAlarm` | `BOOL` |
| `_m_EnableAlarm` | `BOOL` |
