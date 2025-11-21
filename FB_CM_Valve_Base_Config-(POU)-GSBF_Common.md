[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_CM_Valve_Base_Config (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve_Base/_Config/FB_CM_Valve_Base_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve_Base/_Config/FB_CM_Valve_Base_Config.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_bCfgBiStable` | Property | `BOOL` | | Get/Set configuration |
| [p_bCfgStateOnError](E_CM_Valve_Base_StateOnError_Type-(DUT)-GSBF_Common) | Property | `E_CM_Valve_Base_StateOnError_Type` | | Get/Set configuration |
| `p_tmCfgBiStableDelay` | Property | `TIME` | | Get/Set configuration |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_stCfgEventEntry` | Property | `TcEventEntry` | FB_CM_Base_Config | Optional. Event entry |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_CM_Valve_Base_Config EXTENDS FB_CM_Base_Config IMPLEMENTS ITF_CM_Valve_Base_Config
VAR
	s_bCfgBiStable			: BOOL;
	s_tmCfgBiStableDelay	: TIME; 
	s_bCfgStateOnError		: E_CM_Valve_Base_StateOnError_Type; 
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bCfgBiStable` | `BOOL` | `` |  |
| `s_tmCfgBiStableDelay` | `TIME` | `` |  |
| `s_bCfgStateOnError` | [E_CM_Valve_Base_StateOnError_Type](E_CM_Valve_Base_StateOnError_Type-%28DUT%29-GSBF_Common) | `` |  |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bCfgBiStable` | `BOOL` |
| `p_bCfgStateOnError` | `E_CM_Valve_Base_StateOnError_Type` |
| `p_tmCfgBiStableDelay` | `TIME` |
