[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_CM_ServoVirtual_Config (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoVirtual/_Config/FB_CM_ServoVirtual_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoVirtual/_Config/FB_CM_ServoVirtual_Config.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `m_Main` | Method | `` | FB_Base | Main method of the FB |
| `p_bEnableManualForward` | Property | `BOOL` | FB_CM_Servo_Base_Config | Get/Set configuration |
| `p_bEnableManualReverse` | Property | `BOOL` | FB_CM_Servo_Base_Config | Get/Set configuration |
| `p_itfAlmNotReady` | Property | `ITF_AlarmHandler_Config` | FB_CM_Servo_Base_Config | Get/Set configuration |
| `p_bEnableCalibration` | Property | `BOOL` | FB_CM_Encoder_Base_Config | Get/Set configuration |
| `p_eAxisType` | Property | `E_CM_Encoder_AxisType` | FB_CM_Encoder_Base_Config | Get/Set configuration |
| `p_fSetReferencePos` | Property | `LREAL` | FB_CM_Encoder_Base_Config | Get/Set configuration |
| `p_itfAlmAxis` | Property | `ITF_AlarmHandler_Config` | FB_CM_Encoder_Base_Config | Get/Set configuration |
| `p_itfAlmServoCommand` | Property | `ITF_AlarmHandler_Config` | FB_CM_Encoder_Base_Config | Get/Set configuration |
| `p_itfAlmWriteEncoderOffset` | Property | `ITF_AlarmHandler_Config` | FB_CM_Encoder_Base_Config | Get/Set configuration |
| `p_stCfgEventEntry` | Property | `TcEventEntry` | FB_CM_Base_Config | Optional. Event entry |
| `p_sInstancePath` | Property | `T_MaxString` | FB_Base |  |

## Declaration

```st
FUNCTION_BLOCK FB_CM_ServoVirtual_Config EXTENDS FB_CM_Servo_Base_Config IMPLEMENTS ITF_CM_ServoVirtual_Config
```
