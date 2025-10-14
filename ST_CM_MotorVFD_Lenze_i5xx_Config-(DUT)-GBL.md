[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD_Lenze_i5xx/_DUTs/ST_CM_MotorVFD_Lenze_i5xx_Config.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD_Lenze_i5xx/_DUTs/ST_CM_MotorVFD_Lenze_i5xx_Config.TcDUT)

# ST_CM_MotorVFD_Lenze_i5xx_Config (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_CM_MotorVFD_Lenze_i5xx_Config {
        ST_AlarmCollector_Config stAlarmCollector
        ST_AlarmHandler_Config stAlmDriveError
        ST_AlarmHandler_Config stAlmDriveWarning
        ST_AlarmHandler_Config stAlmCommFault
        ST_AlarmHandler_Config stAlmSlaveStateFault
        ST_AlarmHandler_Config stAlmDriveInitFault
        ST_AlarmHandler_Config stAlmParamReadFault
        ST_AlarmHandler_Config stAlmParamWriteFault
        ST_AlarmHandler_Config stAlmParamRangeFault
        ST_AlarmHandler_Config stAlmDriveNotReady
        ST_AlarmHandler_Config stAlmReverseNotAllowed
        ST_AlarmHandler_Config stAlmInvalidVelocity
        LREAL fVelocityWindowSize
        LREAL fvelocityScaling_RpmMax
        LREAL fvelocityScaling_RpmMin
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_CM_MotorVFD_Lenze_i5xx_Config structClass
```

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `stAlarmCollector` |[ST_AlarmCollector_Config](ST_AlarmCollector_Config-%28DUT%29-GBL)| `` |
| `stAlmDriveError` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 1, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorVFD_Lenze_i5xx_AlmDriveError)` |
| `stAlmDriveWarning` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 2, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorVFD_Lenze_i5xx_AlmDriveWarning)` |
| `stAlmCommFault` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 3, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorVFD_Lenze_i5xx_AlmCommFault)` |
| `stAlmSlaveStateFault` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 4, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorVFD_Lenze_i5xx_AlmSlaveStateFault)` |
| `stAlmDriveInitFault` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 5, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorVFD_Lenze_i5xx_AlmDriveInitFault)` |
| `stAlmParamReadFault` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 6, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorVFD_Lenze_i5xx_AlmParamReadFault)` |
| `stAlmParamWriteFault` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 7, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorVFD_Lenze_i5xx_AlmParamWriteFault)` |
| `stAlmParamRangeFault` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 8, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorVFD_Lenze_i5xx_AlmParamRangeFault)` |
| `stAlmDriveNotReady` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 9, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorVFD_Lenze_i5xx_AlmDriveNotReady)` |
| `stAlmReverseNotAllowed` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 10, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorVFD_Lenze_i5xx_AlmReverseNotAllowed)` |
| `stAlmInvalidVelocity` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 11, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorVFD_Lenze_i5xx_AlmInvalidVelocity)` |
| `fVelocityWindowSize` |`LREAL`| `10.0` |
| `fvelocityScaling_RpmMax` |`LREAL`| `1500.0` |
| `fvelocityScaling_RpmMin` |`LREAL`| `0.0` |
| `fvelocityScaling_HmiMax` |`LREAL`| `100.0` |
| `fvelocityScaling_HmiMin` |`LREAL`| `0.0` |
| `bAllowReverse` |`BOOL`| `TRUE` |
| `bInvertRotation` |`BOOL`| `FALSE` |
| `fSlowJogSpeed` |`LREAL`| `20.0` |
| `fFastJogSpeed` |`LREAL`| `40.0` |

