[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# FB_CM_ServoAX8000_Config (FUNCTION_BLOCK)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoAX8000/_Config/FB_CM_ServoAX8000_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_ServoAX8000/_Config/FB_CM_ServoAX8000_Config.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `p_bEnableManualReference` | Property | `BOOL` | | Get/Set configuration |
| `p_bMotorHasBrake` | Property | `BOOL` | | Get/Set configuration |
| `p_bReqPosAfterReference` | Property | `BOOL` | | Get/Set configuration |
| [p_eSetReferencetype](E_CM_Servo_ReferenceSwitchType-(DUT)-GSBF_Common) | Property | `E_CM_Servo_ReferenceSwitchType` | | Get/Set configuration |
| `p_fReqPosAfterReference` | Property | `LREAL` | | Get/Set configuration |
| `p_fSetMaxRefDistance` | Property | `LREAL` | | Get/Set configuration |
| `p_fSetMaxTorque` | Property | `LREAL` | | Get/Set configuration |
| `p_fSetReferenceTorque` | Property | `LREAL` | | Get/Set configuration |
| `p_itfAlmNotRef` | Property | `ITF_AlarmHandler_Config` | | Get/Set configuration |
| `p_itfAlmRefRunning` | Property | `ITF_AlarmHandler_Config` | | Get/Set configuration |
| `p_itfAlmRefToLong` | Property | `ITF_AlarmHandler_Config` | | Get/Set configuration |
| `p_itfAlmServoDrive` | Property | `ITF_AlarmHandler_Config` | | Get/Set configuration |
| `p_itfDtReference` | Property | `ITF_DigitalInput_Config` | | Get/Set configuration |
| `p_tmReferenceTimeOut` | Property | `TIME` | | Get/Set configuration |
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
FUNCTION_BLOCK FB_CM_ServoAX8000_Config EXTENDS FB_CM_Servo_Base_Config IMPLEMENTS ITF_CM_ServoAX8000_Config
VAR
    s_itfDtReference 				: ITF_DigitalInput_Config;
    s_itfAlmServoDrive 				: ITF_AlarmHandler_Config; (* Error message from servo drive. Errorcode in s_stHmi. nErrorCode *)
    s_itfAlmRefToLong 				: ITF_AlarmHandler_Config; (* The traveling distance is too long at a reference run *)
    s_itfAlmRefRunning 				: ITF_AlarmHandler_Config;
    s_itfAlmNotRef 					: ITF_AlarmHandler_Config;
    s_fSetMaxTorque 				: LREAL; (* Maximum torque at running in % *)
    s_bMotorHasBrake 				: BOOL; (* False motor has no brake, True motor has brake *)
    s_fSetReferenceTorque 			: LREAL; (* Torque at reference run in % *)
    s_fSetMaxRefDistance 			: LREAL; (* Maximum traveling distance at reference run 0 is alarm disabled *)
    s_tmReferenceTimeOut 			: TIME; (* Maximum reference time at reference run t#0s is alarm disabled *)
    s_bReqPosAfterReference 		: BOOL; (* Enable requested position after manual reference run *)
    s_fReqPosAfterReference 		: LREAL; (* Requested position after manual reference run *)
    s_eSetReferencetype 			: E_CM_Servo_ReferenceSwitchType;
	s_bEnableManualReference 		: BOOL; (*Enable button for manual homing *)
END_VAR
```

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_itfDtReference` | [ITF_DigitalInput_Config](ITF_DigitalInput_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfAlmServoDrive` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | `` | Error message from servo drive. Errorcode in s_stHmi. nErrorCode |
| `s_itfAlmRefToLong` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | `` | The traveling distance is too long at a reference run |
| `s_itfAlmRefRunning` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_itfAlmNotRef` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | `` |  |
| `s_fSetMaxTorque` | `LREAL` | `` | Maximum torque at running in % |
| `s_bMotorHasBrake` | `BOOL` | `` | False motor has no brake, True motor has brake |
| `s_fSetReferenceTorque` | `LREAL` | `` | Torque at reference run in % |
| `s_fSetMaxRefDistance` | `LREAL` | `` | Maximum traveling distance at reference run 0 is alarm disabled |
| `s_tmReferenceTimeOut` | `TIME` | `` | Maximum reference time at reference run t#0s is alarm disabled |
| `s_bReqPosAfterReference` | `BOOL` | `` | Enable requested position after manual reference run |
| `s_fReqPosAfterReference` | `LREAL` | `` | Requested position after manual reference run |
| `s_eSetReferencetype` | [E_CM_Servo_ReferenceSwitchType](E_CM_Servo_ReferenceSwitchType-%28DUT%29-GSBF_Common) | `` |  |
| `s_bEnableManualReference` | `BOOL` | `` | Enable button for manual homing |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bEnableManualReference` | `BOOL` |
| `p_bMotorHasBrake` | `BOOL` |
| `p_bReqPosAfterReference` | `BOOL` |
| `p_eSetReferencetype` | `E_CM_Servo_ReferenceSwitchType` |
| `p_fReqPosAfterReference` | `LREAL` |
| `p_fSetMaxRefDistance` | `LREAL` |
| `p_fSetMaxTorque` | `LREAL` |
| `p_fSetReferenceTorque` | `LREAL` |
| `p_itfAlmNotRef` | `ITF_AlarmHandler_Config` |
| `p_itfAlmRefRunning` | `ITF_AlarmHandler_Config` |
| `p_itfAlmRefToLong` | `ITF_AlarmHandler_Config` |
| `p_itfAlmServoDrive` | `ITF_AlarmHandler_Config` |
| `p_itfDtReference` | `ITF_DigitalInput_Config` |
| `p_tmReferenceTimeOut` | `TIME` |
