[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/_DUTs/ST_CM_MotorDol_Config.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorDol/_DUTs/ST_CM_MotorDol_Config.TcDUT)

# ST_CM_MotorDol_Config (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_CM_MotorDol_Config {
        ST_DigitalInput_Config stThThermOk
        ST_DigitalInput_Config stFbForward
        ST_DigitalInput_Config stFbReverse
        ST_DigitalInput_Config stEndSwitchFwd
        ST_DigitalInput_Config stEndSwitchRev
        ST_DigitalOutput_Config stStart
        ST_DigitalOutput_Config stForward
        ST_DigitalOutput_Config stReverse
        ST_AlarmCollector_Config stAlarmCollector
        ST_AlarmHandler_Config stAlmThermal
        ST_AlarmHandler_Config stAlmFeedback
        ST_AlarmHandler_Config stAlmEndSwitchFwd
        ST_AlarmHandler_Config stAlmEndSwitchRev
        TIME tmReversingDelay
        TIME tmStartDelay
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_CM_MotorDol_Config structClass
```

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `stThThermOk` |[ST_DigitalInput_Config](ST_DigitalInput_Config-%28DUT%29-GBL)| `` |
| `stFbForward` |[ST_DigitalInput_Config](ST_DigitalInput_Config-%28DUT%29-GBL)| `` |
| `stFbReverse` |[ST_DigitalInput_Config](ST_DigitalInput_Config-%28DUT%29-GBL)| `` |
| `stEndSwitchFwd` |[ST_DigitalInput_Config](ST_DigitalInput_Config-%28DUT%29-GBL)| `` |
| `stEndSwitchRev` |[ST_DigitalInput_Config](ST_DigitalInput_Config-%28DUT%29-GBL)| `` |
| `stStart` |[ST_DigitalOutput_Config](ST_DigitalOutput_Config-%28DUT%29-GBL)| `` |
| `stForward` |[ST_DigitalOutput_Config](ST_DigitalOutput_Config-%28DUT%29-GBL)| `` |
| `stReverse` |[ST_DigitalOutput_Config](ST_DigitalOutput_Config-%28DUT%29-GBL)| `` |
| `stAlarmCollector` |[ST_AlarmCollector_Config](ST_AlarmCollector_Config-%28DUT%29-GBL)| `` |
| `stAlmThermal` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 1, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorDol_AlmThermal)` |
| `stAlmFeedback` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 2, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorDol_AlmFeedback)` |
| `stAlmEndSwitchFwd` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 3, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorDol_AlmEndSwitchFwd)` |
| `stAlmEndSwitchRev` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 4, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_MotorDol_AlmEndSwitchRev)` |
| `tmReversingDelay` |`TIME`| `TIME#1S0MS` |
| `tmStartDelay` |`TIME`| `TIME#0MS` |
| `tmOutputStartDelay` |`TIME`| `TIME#25MS` |
| `bEnableReverse` |`BOOL`| `FALSE` |
| `bThermalContactAvailable` |`BOOL`| `FALSE` |
| `bFeedbackContactAvailable` |`BOOL`| `FALSE` |
| `tmFeedbackContactDelay` |`TIME`| `TIME#1S` |

