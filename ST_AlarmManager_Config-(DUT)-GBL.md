[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/AlarmManager/_DUTs/ST_AlarmManager_Config.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/AlarmManagement/AlarmManager/_DUTs/ST_AlarmManager_Config.TcDUT)

# ST_AlarmManager_Config (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_AlarmManager_Config {
        ARRAY[1..Param_Alarms.c_nAlarmManager_MaxNrOfResetBtn] OF ST_DigitalInput_Config stDiBtnReset
        ARRAY[1..Param_Alarms.c_nAlarmManager_MaxNrOfResetBtn] OF ST_DigitalOutput_Config stDoResetLight
        TIME tmResetCommand_PulseTime
        TIME tmResetLight_FlashTime
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_AlarmManager_Config structClass
```

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `stDiBtnReset` |`ARRAY[1..Param_Alarms.c_nAlarmManager_MaxNrOfResetBtn] OF ST_DigitalInput_Config`| `` |
| `stDoResetLight` |`ARRAY[1..Param_Alarms.c_nAlarmManager_MaxNrOfResetBtn] OF ST_DigitalOutput_Config`| `` |
| `tmResetCommand_PulseTime` |`TIME`| `T#1S` |
| `tmResetLight_FlashTime` |`TIME`| `T#500MS` |

