[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Ethercat/EtherCat_NetworkStatus/FB_EtherCat_NetworkStatus.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Ethercat/EtherCat_NetworkStatus/FB_EtherCat_NetworkStatus.TcPOU)

# FB_EtherCat_NetworkStatus (FUNCTION_BLOCK)

## Declaration

```st
{attribute 'reflection' := ''}
FUNCTION_BLOCK FB_EtherCat_NetworkStatus EXTENDS FB_Base
VAR_INPUT
	i_bReqEnable					: BOOL;		//	Enable modules and alarms 
	i_bSimulateEcatMasterState_Ok	: BOOL;
	i_itfAlarmCollector				: ITF_AlarmCollector_Connector;
END_VAR
VAR_OUTPUT
	q_bStaNetworkOk				: BOOL;		//	Network is Ok 
END_VAR
VAR
	s_bSimulateEcatMasterState	: BOOL; 	// Simulate ethercat master state, set state ok	

	s_bNetworkOk				: BOOL;
	s_tonNetWorkOk				: TON;
	
	s_bEnableEcatMasterDiag 	: ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF BOOL;
	s_fbEcatMasterDiag 			: ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF FB_EtherCat_Master;
	
// Config
	s_fbConfig			: FB_EtherCat_NetworkStatus_Config;
	
	
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqEnable` | `BOOL` | `` | Enable modules and alarms |
| `i_bSimulateEcatMasterState_Ok` | `BOOL` | `` |  |
| `i_itfAlarmCollector` | `ITF_AlarmCollector_Connector` | `` |  |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaNetworkOk` | `BOOL` | `` | Network is Ok |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bSimulateEcatMasterState` | `BOOL` | `` | Simulate ethercat master state, set state ok |
| `s_bNetworkOk` | `BOOL` | `` |  |
| `s_tonNetWorkOk` | `TON` | `` |  |
| `s_bEnableEcatMasterDiag` | `ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF BOOL` | `` |  |
| `s_fbEcatMasterDiag` | `ARRAY[1..Param_Machine.c_nNrOfEthercatMasters] OF FB_EtherCat_Master` | `` |  |
| `s_fbConfig` | `FB_EtherCat_NetworkStatus_Config` | `` | Config |

## Methods

| Name | Returns |
| ---- | ------- |
| `m_Main` | `` |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfConfig` | `` |
