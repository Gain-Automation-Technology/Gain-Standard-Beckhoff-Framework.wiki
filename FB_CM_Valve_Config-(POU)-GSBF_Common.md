[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_CM_Valve_Config (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Config/FB_CM_Valve_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Valve/CM_Valve/_Config/FB_CM_Valve_Config.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_itfCfgAlmFeedbackBothOn` | Property | `ITF_AlarmHandler_Config` | | Get/Set configuration |
| `p_itfCfgAlmFeedbackOff` | Property | `ITF_AlarmHandler_Config` | | Get/Set configuration |
| `p_itfCfgAlmFeedbackOn` | Property | `ITF_AlarmHandler_Config` | | Get/Set configuration |
| `p_ItfFeedbackOff` | Property | `ITF_DigitalInput_Config` | | Get/Set configuration |
| `p_ItfFeedbackOn` | Property | `ITF_DigitalInput_Config` | | Get/Set configuration |
| `p_itfVvOff` | Property | `ITF_DigitalOutput_Config` | | Get/Set configuration |
| `p_itfVvOn` | Property | `ITF_DigitalOutput_Config` | | Get/Set configuration |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_bCfgBiStable` | Property | `BOOL` | FB_CM_Valve_Base_Config | Get/Set configuration |
| `p_bCfgStateOnError` | Property | `E_CM_Valve_Base_StateOnError_Type` | FB_CM_Valve_Base_Config | Get/Set configuration |
| `p_tmCfgBiStableDelay` | Property | `TIME` | FB_CM_Valve_Base_Config | Get/Set configuration |
| `p_stCfgEventEntry` | Property | `TcEventEntry` | FB_CM_Base_Config | Optional. Event entry |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_CM_Valve_Config EXTENDS FB_CM_Valve_Base_Config IMPLEMENTS ITF_CM_Valve_Config
VAR
	s_itfCfgAlmFeedbackOn			: ITF_AlarmHandler_Config;
	s_itfCfgAlmFeedbackOff			: ITF_AlarmHandler_Config;
	s_itfCfgAlmFeedbackBothOn		: ITF_AlarmHandler_Config;
	
	s_itfFeedbackOn					: ITF_DigitalInput_Config;		(* Number of digital inputs configs for the feedback of the valve when ON *)
	s_itfFeedbackOff				: ITF_DigitalInput_Config;		(* Number of digital inputs configs for the feedback of the valve when OFF *)
	s_itfVvOn						: ITF_DigitalOutput_Config;		(* output control direction ON *)
	s_itfVvOff						: ITF_DigitalOutput_Config;		(* output control direction OFF *)
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfCfgAlmFeedbackOn` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfCfgAlmFeedbackOff` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfCfgAlmFeedbackBothOn` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfFeedbackOn` | [ITF_DigitalInput_Config](ITF_DigitalInput_Config-%28ITF%29-GSBF_Common) | `` | Number of digital inputs configs for the feedback of the valve when ON |
| `s_itfFeedbackOff` | [ITF_DigitalInput_Config](ITF_DigitalInput_Config-%28ITF%29-GSBF_Common) | `` | Number of digital inputs configs for the feedback of the valve when OFF |
| `s_itfVvOn` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | `` | output control direction ON |
| `s_itfVvOff` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | `` | output control direction OFF |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfCfgAlmFeedbackBothOn` | `ITF_AlarmHandler_Config` |
| `p_itfCfgAlmFeedbackOff` | `ITF_AlarmHandler_Config` |
| `p_itfCfgAlmFeedbackOn` | `ITF_AlarmHandler_Config` |
| `p_ItfFeedbackOff` | `ITF_DigitalInput_Config` |
| `p_ItfFeedbackOn` | `ITF_DigitalInput_Config` |
| `p_itfVvOff` | `ITF_DigitalOutput_Config` |
| `p_itfVvOn` | `ITF_DigitalOutput_Config` |
