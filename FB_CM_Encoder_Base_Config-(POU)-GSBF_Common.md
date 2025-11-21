[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_CM_Encoder_Base_Config (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_Config/FB_CM_Encoder_Base_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_Config/FB_CM_Encoder_Base_Config.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_bEnableCalibration` | Property | `BOOL` | | Get/Set configuration |
| [p_eAxisType](E_CM_Encoder_AxisType-(DUT)-GSBF_Common) | Property | `E_CM_Encoder_AxisType` | | Get/Set configuration |
| `p_fSetReferencePos` | Property | `LREAL` | | Get/Set configuration |
| `p_itfAlmAxis` | Property | `ITF_AlarmHandler_Config` | | Get/Set configuration |
| `p_itfAlmServoCommand` | Property | `ITF_AlarmHandler_Config` | | Get/Set configuration |
| `p_itfAlmWriteEncoderOffset` | Property | `ITF_AlarmHandler_Config` | | Get/Set configuration |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_stCfgEventEntry` | Property | `TcEventEntry` | FB_CM_Base_Config | Optional. Event entry |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_CM_Encoder_Base_Config EXTENDS FB_CM_Base_Config IMPLEMENTS ITF_CM_Encoder_Base_Config
VAR
    s_itfAlmServoCommand : ITF_AlarmHandler_Config; (* Error function commands *)
    s_itfAlmWriteEncoderOffset : ITF_AlarmHandler_Config; (* Timeout uploading encoder offset *)
	s_itfAlmAxis : ITF_AlarmHandler_Config; (* NC axis has an alarm *)
    s_eAxisType : E_CM_Encoder_AxisType; (* Axis type - used for sending the act pos to hmi *)
    s_bEnableCalibration : BOOL; (* Enable Calibration button only available with an absolute encoder *)
    s_fSetReferencePos : LREAL; (* Reference position *)
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfAlmServoCommand` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | `` | Error function commands |
| `s_itfAlmWriteEncoderOffset` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | `` | Timeout uploading encoder offset |
| `s_itfAlmAxis` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | `` | NC axis has an alarm |
| `s_eAxisType` | [E_CM_Encoder_AxisType](E_CM_Encoder_AxisType-%28DUT%29-GSBF_Common) | `` | Axis type - used for sending the act pos to hmi |
| `s_bEnableCalibration` | `BOOL` | `` | Enable Calibration button only available with an absolute encoder |
| `s_fSetReferencePos` | `LREAL` | `` | Reference position |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bEnableCalibration` | `BOOL` |
| `p_eAxisType` | `E_CM_Encoder_AxisType` |
| `p_fSetReferencePos` | `LREAL` |
| `p_itfAlmAxis` | `ITF_AlarmHandler_Config` |
| `p_itfAlmServoCommand` | `ITF_AlarmHandler_Config` |
| `p_itfAlmWriteEncoderOffset` | `ITF_AlarmHandler_Config` |
