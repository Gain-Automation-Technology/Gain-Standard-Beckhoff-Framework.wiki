[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_CM_MotorDol_Config (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Config/FB_CM_MotorDol_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol/_Config/FB_CM_MotorDol_Config.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_itfAlmFeedbackFwd` | Property | `ITF_AlarmHandler_Config` | | Get/Set configuration |
| `p_itfAlmFeedbackRev` | Property | `ITF_AlarmHandler_Config` | | Get/Set configuration |
| `p_itfAlmThermal` | Property | `ITF_AlarmHandler_Config` | | Get/Set configuration |
| `p_itfFbForward` | Property | `itf_DigitalInput_Config` | | Get/Set configuration |
| `p_itfFbReverse` | Property | `itf_DigitalInput_Config` | | Get/Set configuration |
| `p_itfForward` | Property | `itf_DigitalOutput_Config` | | Get/Set configuration |
| `p_itfReverse` | Property | `itf_DigitalOutput_Config` | | Get/Set configuration |
| `p_itfStart` | Property | `itf_DigitalOutput_Config` | | Get/Set configuration |
| `p_itfThThermOk` | Property | `itf_DigitalInput_Config` | | Get/Set configuration |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_bCfgEnableReverse` | Property | `BOOL` | FB_CM_Motor_Base_Config | Get/Set configuration |
| `p_tmCfgOutputStartDelay` | Property | `TIME` | FB_CM_Motor_Base_Config | Get/Set configuration |
| `p_tmCfgReversingDelay` | Property | `TIME` | FB_CM_Motor_Base_Config | Get/Set configuration |
| `p_tmCfgStartDelay` | Property | `TIME` | FB_CM_Motor_Base_Config | Get/Set configuration |
| `p_stCfgEventEntry` | Property | `TcEventEntry` | FB_CM_Base_Config | Optional. Event entry |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_CM_MotorDol_Config EXTENDS FB_CM_Motor_Base_Config IMPLEMENTS ITF_CM_MotorDol_Config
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
| `s_itfThThermOk` | [ITF_DigitalInput_Config](ITF_DigitalInput_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfFbForward` | [ITF_DigitalInput_Config](ITF_DigitalInput_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfFbReverse` | [ITF_DigitalInput_Config](ITF_DigitalInput_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfStart` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfForward` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfReverse` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfAlmThermal` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfAlmFeedbackFwd` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfAlmFeedbackRev` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | `` |  |

## Properties

| Name | Type |
| ---- | ---- |
| `p_itfAlmFeedbackFwd` | `ITF_AlarmHandler_Config` |
| `p_itfAlmFeedbackRev` | `ITF_AlarmHandler_Config` |
| `p_itfAlmThermal` | `ITF_AlarmHandler_Config` |
| `p_itfFbForward` | `itf_DigitalInput_Config` |
| `p_itfFbReverse` | `itf_DigitalInput_Config` |
| `p_itfForward` | `itf_DigitalOutput_Config` |
| `p_itfReverse` | `itf_DigitalOutput_Config` |
| `p_itfStart` | `itf_DigitalOutput_Config` |
| `p_itfThThermOk` | `itf_DigitalInput_Config` |
