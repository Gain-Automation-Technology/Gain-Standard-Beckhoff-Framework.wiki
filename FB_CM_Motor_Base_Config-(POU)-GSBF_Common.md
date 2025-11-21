[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_CM_Motor_Base_Config (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/_Config/FB_CM_Motor_Base_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_Motor_Base/_Config/FB_CM_Motor_Base_Config.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_bCfgEnableReverse` | Property | `BOOL` | | Get/Set configuration |
| `p_tmCfgOutputStartDelay` | Property | `TIME` | | Get/Set configuration |
| `p_tmCfgReversingDelay` | Property | `TIME` | | Get/Set configuration |
| `p_tmCfgStartDelay` | Property | `TIME` | | Get/Set configuration |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_stCfgEventEntry` | Property | `TcEventEntry` | FB_CM_Base_Config | Optional. Event entry |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_CM_Motor_Base_Config EXTENDS FB_CM_Base_Config IMPLEMENTS ITF_CM_Motor_Base_Config 
VAR
	s_bCfgEnableReverse		: BOOL;
	s_tmCfgOutputStartDelay	: TIME;
	s_tmCfgReversingDelay	: TIME;
	s_tmCfgStartDelay		: TIME;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bCfgEnableReverse` | `BOOL` | `` |  |
| `s_tmCfgOutputStartDelay` | `TIME` | `` |  |
| `s_tmCfgReversingDelay` | `TIME` | `` |  |
| `s_tmCfgStartDelay` | `TIME` | `` |  |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bCfgEnableReverse` | `BOOL` |
| `p_tmCfgOutputStartDelay` | `TIME` |
| `p_tmCfgReversingDelay` | `TIME` |
| `p_tmCfgStartDelay` | `TIME` |
