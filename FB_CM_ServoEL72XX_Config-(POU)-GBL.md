[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_ServoEL72xx/_Config/FB_CM_ServoEL72XX_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/CM_ServoEL72xx/_Config/FB_CM_ServoEL72XX_Config.TcPOU)

# FB_CM_ServoEL72XX_Config (FUNCTION_BLOCK)

## Declaration

```st
FUNCTION_BLOCK FB_CM_ServoEL72XX_Config EXTENDS FB_CM_Servo_Base_Config IMPLEMENTS ITF_CM_ServoEL72XX_Config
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
| `s_itfDtReference` | `ITF_DigitalInput_Config` | `` |  |
| `s_itfAlmServoDrive` | `ITF_AlarmHandler_Config` | `` | Error message from servo drive. Errorcode in s_stHmi. nErrorCode |
| `s_itfAlmRefToLong` | `ITF_AlarmHandler_Config` | `` | The traveling distance is too long at a reference run |
| `s_itfAlmRefRunning` | `ITF_AlarmHandler_Config` | `` |  |
| `s_itfAlmNotRef` | `ITF_AlarmHandler_Config` | `` |  |
| `s_fSetMaxTorque` | `LREAL` | `` | Maximum torque at running in % |
| `s_bMotorHasBrake` | `BOOL` | `` | False motor has no brake, True motor has brake |
| `s_fSetReferenceTorque` | `LREAL` | `` | Torque at reference run in % |
| `s_fSetMaxRefDistance` | `LREAL` | `` | Maximum traveling distance at reference run 0 is alarm disabled |
| `s_tmReferenceTimeOut` | `TIME` | `` | Maximum reference time at reference run t#0s is alarm disabled |
| `s_bReqPosAfterReference` | `BOOL` | `` | Enable requested position after manual reference run |
| `s_fReqPosAfterReference` | `LREAL` | `` | Requested position after manual reference run |
| `s_eSetReferencetype` | [E_CM_Servo_ReferenceSwitchType](E_CM_Servo_ReferenceSwitchType-%28DUT%29-GBL) | `` |  |
| `s_bEnableManualReference` | `BOOL` | `` | Enable button for manual homing |

## Properties

| Name | Type |
| ---- | ---- |
| `p_bEnableManualReference` | `` |
| `p_bMotorHasBrake` | `` |
| `p_bReqPosAfterReference` | `` |
| `p_eSetReferencetype` | `` |
| `p_fReqPosAfterReference` | `` |
| `p_fSetMaxRefDistance` | `` |
| `p_fSetMaxTorque` | `` |
| `p_fSetReferenceTorque` | `` |
| `p_itfAlmNotRef` | `` |
| `p_itfAlmRefRunning` | `` |
| `p_itfAlmRefToLong` | `` |
| `p_itfAlmServoDrive` | `` |
| `p_itfDtReference` | `` |
| `p_tmReferenceTimeOut` | `` |
