[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_CM_MotorVFD_Config (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_Config/FB_CM_MotorVFD_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorVFD/_Config/FB_CM_MotorVFD_Config.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_bCfgEnableActSpeedFeedBack` | Property | `BOOL` | | Get/Set configuration |
| `p_itfActCurrent` | Property | `ITF_AnalogInput_Config` | | Get/Set configuration |
| `p_itfActSpeed` | Property | `ITF_AnalogInput_Config` | | Get/Set configuration |
| `p_itfAlmDriveOverload` | Property | `ITF_AlarmHandler_Config` | | Get/Set configuration |
| `p_itfAlmThermal` | Property | `ITF_AlarmHandler_Config` | | Get/Set configuration |
| `p_itfDirection` | Property | `itf_DigitalOutput_Config` | | Get/Set configuration |
| `p_itfDriveOverload` | Property | `ITF_DigitalInput_Config` | | Get/Set configuration |
| `p_itfReset` | Property | `ITF_DigitalOutput_Config` | | Get/Set configuration |
| `p_itfRun` | Property | `itf_DigitalOutput_Config` | | Get/Set configuration |
| `p_itfSetSpeed` | Property | `ITF_AnalogOutput_config` | | Get/Set configuration |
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
FUNCTION_BLOCK FB_CM_MotorVFD_Config EXTENDS FB_CM_Motor_Base_Config IMPLEMENTS ITF_CM_MotorVFD_Config
VAR
	s_bCfgEnableActSpeedFeedBack		: BOOL;
	
    s_itfThThermOk 						: ITF_DigitalInput_Config;
	s_itfDriveOverload					: ITF_DigitalInput_Config;
	
	s_itfActSpeed						: ITF_AnalogInput_Config;
	s_itfActCurrent						: ITF_AnalogInput_Config;

    s_itfStart 							: ITF_DigitalOutput_Config;
    s_itfForward 						: ITF_DigitalOutput_Config;
    s_itfReverse 						: ITF_DigitalOutput_Config;
	s_itfReset 							: ITF_DigitalOutput_Config;	
	
	s_itfSetSpeed						: ITF_AnalogOutput_Config;
	s_itfSetRampUp						: ITF_AnalogOutput_Config;
	s_itfSetRampDown					: ITF_AnalogOutput_Config;
	
    s_itfAlmThermal		 				: ITF_AlarmHandler_Config;
	s_itfAlmDriveOverload				: ITF_AlarmHandler_Config;
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_bCfgEnableActSpeedFeedBack` | `BOOL` | `` |  |
| `s_itfThThermOk` | [ITF_DigitalInput_Config](ITF_DigitalInput_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfDriveOverload` | [ITF_DigitalInput_Config](ITF_DigitalInput_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfActSpeed` | [ITF_AnalogInput_Config](ITF_AnalogInput_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfActCurrent` | [ITF_AnalogInput_Config](ITF_AnalogInput_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfStart` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfForward` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfReverse` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfReset` | [ITF_DigitalOutput_Config](ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfSetSpeed` | `ITF_AnalogOutput_Config` | `` |  |
| `s_itfSetRampUp` | `ITF_AnalogOutput_Config` | `` |  |
| `s_itfSetRampDown` | `ITF_AnalogOutput_Config` | `` |  |
| `s_itfAlmThermal` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfAlmDriveOverload` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | `` |  |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bCfgEnableActSpeedFeedBack` | `BOOL` |
| `p_itfActCurrent` | `ITF_AnalogInput_Config` |
| `p_itfActSpeed` | `ITF_AnalogInput_Config` |
| `p_itfAlmDriveOverload` | `ITF_AlarmHandler_Config` |
| `p_itfAlmThermal` | `ITF_AlarmHandler_Config` |
| `p_itfDirection` | `itf_DigitalOutput_Config` |
| `p_itfDriveOverload` | `ITF_DigitalInput_Config` |
| `p_itfReset` | `ITF_DigitalOutput_Config` |
| `p_itfRun` | `itf_DigitalOutput_Config` |
| `p_itfSetSpeed` | `ITF_AnalogOutput_config` |
| `p_itfStart` | `itf_DigitalOutput_Config` |
| `p_itfThThermOk` | `itf_DigitalInput_Config` |
