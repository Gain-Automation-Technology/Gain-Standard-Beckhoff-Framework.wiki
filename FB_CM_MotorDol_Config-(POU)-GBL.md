[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Config/FB_CM_MotorDol_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Config/FB_CM_MotorDol_Config.TcPOU)

# FB_CM_MotorDol_Config (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_CM_MotorDol_Config EXTENDS FB_CM_MotorDol_Base_Config IMPLEMENTS ITF_CM_MotorDol_Config
VAR
    s_itfThThermOk 						: ITF_DigitalInput_Config;
    s_itfFbForward 						: ITF_DigitalInput_Config;
    s_itfFbReverse 						: ITF_DigitalInput_Config;

    s_itfStart 							: ITF_DigitalOutput_Config;
    s_itfForward 						: ITF_DigitalOutput_Config;
    s_itfReverse 						: ITF_DigitalOutput_Config;
	
    s_itfAlmThermal		 				: ITF_AlarmHandler_Config;
    s_itfAlmFeedbackFwd					: ITF_AlarmHandler_Config;
    s_itfAlmFeedbackRev					: ITF_AlarmHandler_Config;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfThThermOk` | `ITF_DigitalInput_Config` | `` |  |
| `s_itfFbForward` | `ITF_DigitalInput_Config` | `` |  |
| `s_itfFbReverse` | `ITF_DigitalInput_Config` | `` |  |
| `s_itfStart` | `ITF_DigitalOutput_Config` | `` |  |
| `s_itfForward` | `ITF_DigitalOutput_Config` | `` |  |
| `s_itfReverse` | `ITF_DigitalOutput_Config` | `` |  |
| `s_itfAlmThermal` | `ITF_AlarmHandler_Config` | `` |  |
| `s_itfAlmFeedbackFwd` | `ITF_AlarmHandler_Config` | `` |  |
| `s_itfAlmFeedbackRev` | `ITF_AlarmHandler_Config` | `` |  |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfAlmFeedbackFwd` | `` |
| `p_itfAlmFeedbackRev` | `` |
| `p_itfAlmThermal` | `` |
| `p_itfFbForward` | `` |
| `p_itfFbReverse` | `` |
| `p_itfForward` | `` |
| `p_itfReverse` | `` |
| `p_itfStart` | `` |
| `p_itfThThermOk` | `` |
