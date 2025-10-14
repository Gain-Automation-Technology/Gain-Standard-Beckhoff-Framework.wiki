[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol_AnalogPositionFeedback/_DUTs/ST_CM_MotorDol_AF_Config.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorDol_AnalogPositionFeedback/_DUTs/ST_CM_MotorDol_AF_Config.TcDUT)

# ST_CM_MotorDol_AF_Config (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_CM_MotorDol_AF_Config {
        ST_CM_MotorDol_Config stCmMotorDol
        ST_AnalogInput_Config stFbPosition
        ST_AlarmHandler_Config stAlmNotInPosition
        ST_AlarmHandler_Config stAlmFeedbackPosition
        ST_AlarmHandler_Config stAlmSoftLimitFwd
        ST_AlarmHandler_Config stAlmSoftLimitRev
        LREAL fPositionOffset
        LREAL fPositionLimitMax
        LREAL fPositionLimitMin
        LREAL fStopDistance_Fwd
        LREAL fStopDistance_Rev
        LREAL fInPositionWindow
        LREAL fFeedbackPositionDeviation
        TIME tmMaxTimeRampDown
        TIME tmMaxTimePositioning
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_CM_MotorDol_AF_Config structClass
```

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `stCmMotorDol` |[ST_CM_MotorDol_Config](ST_CM_MotorDol_Config-%28DUT%29-GBL)| `` |
| `stFbPosition` |[ST_AnalogInput_Config](ST_AnalogInput_Config-%28DUT%29-GBL)| `` |
| `stAlmNotInPosition` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 10, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorDol_AF_AlmNotInPosition)` |
| `stAlmFeedbackPosition` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 11, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorDol_AF_AlmFeedbackPosition)` |
| `stAlmSoftLimitFwd` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 12, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorDol_AF_AlmSoftLimitFwd)` |
| `stAlmSoftLimitRev` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 13, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorDol_AF_AlmSoftLimitRev)` |
| `fPositionOffset` |`LREAL`| `0.0` |
| `fPositionLimitMax` |`LREAL`| `999999.0` |
| `fPositionLimitMin` |`LREAL`| `-999999.0` |
| `fStopDistance_Fwd` |`LREAL`| `1.0` |
| `fStopDistance_Rev` |`LREAL`| `1.0` |
| `tmMaxTimeRampDown` |`TIME`| `T#5S` |
| `fInPositionWindow` |`LREAL`| `1.0` |
| `tmMaxTimePositioning` |`TIME`| `T#10S` |
| `fFeedbackPositionDeviation` |`LREAL`| `0.1` |

