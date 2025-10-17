[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Servo_Base/_Config/FB_CM_Servo_Base_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_Servo_Base/_Config/FB_CM_Servo_Base_Config.TcPOU)

# FB_CM_Servo_Base_Config (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_CM_Servo_Base_Config EXTENDS FB_CM_Encoder_Base_Config  IMPLEMENTS ITF_CM_Servo_Base_Config
VAR
    s_itfAlmNotReady : ITF_AlarmHandler_Config; (* The drive has no power *)
    s_bEnableManualForward : BOOL; (* Manual forward enabled *)
    s_bEnableManualReverse : BOOL; (* Manual Reverse enabled *)
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfAlmNotReady` | `ITF_AlarmHandler_Config` | `` | The drive has no power |
| `s_bEnableManualForward` | `BOOL` | `` | Manual forward enabled |
| `s_bEnableManualReverse` | `BOOL` | `` | Manual Reverse enabled |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bEnableManualForward` | `` |
| `p_bEnableManualReverse` | `` |
| `p_itfAlmNotReady` | `` |
