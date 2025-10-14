[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Valve/CM_Valve/_DUTs/ST_CM_Valve_Config.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Valve/CM_Valve/_DUTs/ST_CM_Valve_Config.TcDUT)

# ST_CM_Valve_Config (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_CM_Valve_Config {
        ARRAY[1..Param_Machine.c_nCmValve_MaxNrOfFeedbacks] OF ST_DigitalInput_Config astFeedbackOn
        ARRAY[1..Param_Machine.c_nCmValve_MaxNrOfFeedbacks] OF ST_DigitalInput_Config astFeedbackOff
        ST_DigitalOutput_Config stVvOn
        ST_DigitalOutput_Config stVvOff
        ST_AlarmCollector_Config stAlarmCollector
        ST_AlarmHandler_Config stAlmOn
        ST_AlarmHandler_Config stAlmOff
        ST_AlarmHandler_Config stAlmBothOn
        ST_CM_Valve_Config_Hw stHardware
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_CM_Valve_Config structClass
```

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `astFeedbackOn` |`ARRAY[1..Param_Machine.c_nCmValve_MaxNrOfFeedbacks] OF ST_DigitalInput_Config`| `` |
| `astFeedbackOff` |`ARRAY[1..Param_Machine.c_nCmValve_MaxNrOfFeedbacks] OF ST_DigitalInput_Config`| `` |
| `stVvOn` |[ST_DigitalOutput_Config](ST_DigitalOutput_Config-%28DUT%29-GBL)| `` |
| `stVvOff` |[ST_DigitalOutput_Config](ST_DigitalOutput_Config-%28DUT%29-GBL)| `` |
| `stAlarmCollector` |[ST_AlarmCollector_Config](ST_AlarmCollector_Config-%28DUT%29-GBL)| `` |
| `stAlmOn` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 1, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_Valve_AlmOn)` |
| `stAlmOff` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 2, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_Valve_AlmOff)` |
| `stAlmBothOn` |[ST_AlarmHandler_Config](ST_AlarmHandler_Config-%28DUT%29-GBL)| `(nIDnr := 3, stEventEntry := TC_EVENTS.ec_GBL_ControlModules.CM_Valve_AlmBothOn)` |
| `stHardware` |[ST_CM_Valve_Config_Hw](ST_CM_Valve_Config_Hw-%28DUT%29-GBL)| `` |

