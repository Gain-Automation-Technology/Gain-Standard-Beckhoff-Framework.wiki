[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_CM_ValveAnalog_Config (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Config/FB_CM_ValveAnalog_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_ValveAnalog/_Config/FB_CM_ValveAnalog_Config.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_fInPosMargin` | Property | `LREAL` | | Get/Set configuration |
| `p_fMaxPosition` | Property | `LREAL` | | Get/Set configuration |
| `p_fMinPosition` | Property | `LREAL` | | Get/Set configuration |
| `p_itfCfgAiActPosition` | Property | `ITF_AnalogInput_Config` | | Get/Set configuration |
| `p_itfCfgAlmFeedbackPosition` | Property | `ITF_AlarmHandler_Config` | | Get/Set configuration |
| `p_itfCfgAlmNotMoving` | Property | `ITF_AlarmHandler_Config` | | Get/Set configuration |
| `p_itfCfgAoReqPosition` | Property | `ITF_AnalogOutput_config` | | Get/Set configuration |
| `p_tmTotalMovingTime` | Property | `TIME` | | Get/Set configuration |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_bCfgBiStable` | Property | `BOOL` | FB_CM_Valve_Base_Config | Get/Set configuration |
| `p_bCfgStateOnError` | Property | `E_CM_Valve_Base_StateOnError_Type` | FB_CM_Valve_Base_Config | Get/Set configuration |
| `p_tmCfgBiStableDelay` | Property | `TIME` | FB_CM_Valve_Base_Config | Get/Set configuration |
| `p_stCfgEventEntry` | Property | `TcEventEntry` | FB_CM_Base_Config | Optional. Event entry |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_CM_ValveAnalog_Config EXTENDS FB_CM_Valve_Base_Config IMPLEMENTS ITF_CM_ValveAnalog_Config
VAR
	s_itfCfgAlmFeedbackPosition		: ITF_AlarmHandler_Config;
	s_itfCfgAlmNotMoving			: ITF_AlarmHandler_Config;
	
	s_itfCfgaoReqPosition			: ITF_AnalogOutput_config;
    s_itfCfgaiActPosition			: ITF_AnalogInput_Config;
	
	s_fMaxPosition					: LREAL;
	s_fMinPosition					: LREAL;
	
	s_fInPosMargin					: LREAL;
	s_tmTotalMovingTime				: TIME;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfCfgAlmFeedbackPosition` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfCfgAlmNotMoving` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfCfgaoReqPosition` | [ITF_AnalogOutput_config](ITF_AnalogOutput_config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfCfgaiActPosition` | [ITF_AnalogInput_Config](ITF_AnalogInput_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_fMaxPosition` | `LREAL` | `` |  |
| `s_fMinPosition` | `LREAL` | `` |  |
| `s_fInPosMargin` | `LREAL` | `` |  |
| `s_tmTotalMovingTime` | `TIME` | `` |  |

## Properties

| Name | Type |
| ---- | ---- |
| `p_fInPosMargin` | `LREAL` |
| `p_fMaxPosition` | `LREAL` |
| `p_fMinPosition` | `LREAL` |
| `p_itfCfgAiActPosition` | `ITF_AnalogInput_Config` |
| `p_itfCfgAlmFeedbackPosition` | `ITF_AlarmHandler_Config` |
| `p_itfCfgAlmNotMoving` | `ITF_AlarmHandler_Config` |
| `p_itfCfgAoReqPosition` | `ITF_AnalogOutput_config` |
| `p_tmTotalMovingTime` | `TIME` |
