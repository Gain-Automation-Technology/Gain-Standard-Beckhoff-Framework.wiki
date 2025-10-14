[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/_DUTs/ST_CM_Servo_Config.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/_DUTs/ST_CM_Servo_Config.TcDUT)

# ST_CM_Servo_Config (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_CM_Servo_Config {
        ST_DigitalInput_Config stDtReference
        ST_AlarmCollector_Config stAlarmCollector
        ST_AlarmHandler_Config stAlmAxis
        ST_AlarmHandler_Config stAlmServoCommand
        ST_AlarmHandler_Config stAlmWriteEncoderOffset
        ST_AlarmHandler_Config stAlmServoDrive
        ST_AlarmHandler_Config stAlmRefToLong
        ST_AlarmHandler_Config stAlmPower
        E_CM_Servo_AxisType eAxisType
        LREAL fSetMaxTorque
        LREAL fSetReferenceTorque
        LREAL fSetReferencePos
        LREAL fSetMaxRefDistance
        BOOL bMotorHasBrake
        TIME tmReferenceTimeOut
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_CM_Servo_Config structClass
```

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `stDtReference` |[ST_DigitalInput_Config](ST_DigitalInput_Config-%28DUT%29-GBL)| `` |
| `stAlarmCollector` |[ST_AlarmCollector_Config](ST_AlarmCollector_Config-%28DUT%29-GBL)| `` |
| `stAlmAxis` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 1, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_Encoder_AlmAxis)` |
| `stAlmServoCommand` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 2, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_Encoder_AlmServoCommand)` |
| `stAlmWriteEncoderOffset` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 3, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_Encoder_AlmWriteEncoderOffset)` |
| `stAlmServoDrive` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 10, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_Servo_AlmServoDrive)` |
| `stAlmRefToLong` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 11, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_Servo_AlmRefToLong)` |
| `stAlmPower` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 12, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_Servo_AlmPower)` |
| `eAxisType` |[E_CM_Servo_AxisType](E_CM_Servo_AxisType-%28DUT%29-GBL)| `E_CM_Servo_AxisType.LINEAR` |
| `fSetMaxTorque` |`LREAL`| `100.0` |
| `bMotorHasBrake` |`BOOL`| `FALSE` |
| `fSetReferenceTorque` |`LREAL`| `100.0` |
| `fSetReferencePos` |`LREAL`| `0.0` |
| `fSetMaxRefDistance` |`LREAL`| `0` |
| `tmReferenceTimeOut` |`TIME`| `T#0S` |
| `bReqPosAfterReference` |`BOOL`| `FALSE` |
| `fReqPosAfterReference` |`LREAL`| `0` |
| `eSetReferencetype` |[E_CM_Servo_ReferenceSwitchType](E_CM_Servo_ReferenceSwitchType-%28DUT%29-GBL)| `E_CM_Servo_ReferenceSwitchType.EXTERNAL` |
| `bEnableManualForward` |`BOOL`| `TRUE` |
| `bEnableManualReverse` |`BOOL`| `TRUE` |
| `bEnableCalibration` |`BOOL`| `FALSE` |
| `bEnableManualReference` |`BOOL`| `FALSE` |

