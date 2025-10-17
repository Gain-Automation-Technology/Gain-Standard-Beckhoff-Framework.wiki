[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Config/FB_CM_Valve_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Valve/CM_Valve/_Config/FB_CM_Valve_Config.TcPOU)

# FB_CM_Valve_Config (FUNCTION_BLOCK)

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
| `s_itfCfgAlmFeedbackOn` | `ITF_AlarmHandler_Config` | `` |  |
| `s_itfCfgAlmFeedbackOff` | `ITF_AlarmHandler_Config` | `` |  |
| `s_itfCfgAlmFeedbackBothOn` | `ITF_AlarmHandler_Config` | `` |  |
| `s_itfFeedbackOn` | `ITF_DigitalInput_Config` | `` | Number of digital inputs configs for the feedback of the valve when ON |
| `s_itfFeedbackOff` | `ITF_DigitalInput_Config` | `` | Number of digital inputs configs for the feedback of the valve when OFF |
| `s_itfVvOn` | `ITF_DigitalOutput_Config` | `` | output control direction ON |
| `s_itfVvOff` | `ITF_DigitalOutput_Config` | `` | output control direction OFF |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfCfgAlmFeedbackBothOn` | `` |
| `p_itfCfgAlmFeedbackOff` | `` |
| `p_itfCfgAlmFeedbackOn` | `` |
| `p_ItfFeedbackOff` | `` |
| `p_ItfFeedbackOn` | `` |
| `p_itfVvOff` | `` |
| `p_itfVvOn` | `` |
