[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_Config/FB_CM_Encoder_Base_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_Config/FB_CM_Encoder_Base_Config.TcPOU)

# FB_CM_Encoder_Base_Config (FUNCTION_BLOCK)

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
| `s_itfAlmServoCommand` | `ITF_AlarmHandler_Config` | `` | Error function commands |
| `s_itfAlmWriteEncoderOffset` | `ITF_AlarmHandler_Config` | `` | Timeout uploading encoder offset |
| `s_itfAlmAxis` | `ITF_AlarmHandler_Config` | `` | NC axis has an alarm |
| `s_eAxisType` | [E_CM_Encoder_AxisType](E_CM_Encoder_AxisType-%28DUT%29-GBL) | `` | Axis type - used for sending the act pos to hmi |
| `s_bEnableCalibration` | `BOOL` | `` | Enable Calibration button only available with an absolute encoder |
| `s_fSetReferencePos` | `LREAL` | `` | Reference position |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bEnableCalibration` | `` |
| `p_eAxisType` | `` |
| `p_fSetReferencePos` | `` |
| `p_itfAlmAxis` | `` |
| `p_itfAlmServoCommand` | `` |
| `p_itfAlmWriteEncoderOffset` | `` |
