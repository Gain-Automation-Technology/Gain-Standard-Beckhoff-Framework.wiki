[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/MachineControlsManagement/_DUTs/ST_MachineControlsManager_Config.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/MachineControlsManagement/_DUTs/ST_MachineControlsManager_Config.TcDUT)

# ST_MachineControlsManager_Config (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_MachineControlsManager_Config {
        ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStartButtons] OF ST_DigitalInput_Config stDiBtnStart
        ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStopButtons] OF ST_DigitalInput_Config stDiBtnStop
        ST_DigitalOutput_Config stDoStartButtonLight
        ST_DigitalOutput_Config stDoStopButtonLight
        TIME tmStartButtonLight_FlashTime
        ST_StackLightsWithHorn_Config stStackLight
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_MachineControlsManager_Config structClass
```

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `stDiBtnStart` |`ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStartButtons] OF ST_DigitalInput_Config`| `` |
| `stDiBtnStop` |`ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStopButtons] OF ST_DigitalInput_Config`| `` |
| `stDoStartButtonLight` |[ST_DigitalOutput_Config](ST_DigitalOutput_Config-%28DUT%29-GBL)| `` |
| `stDoStopButtonLight` |[ST_DigitalOutput_Config](ST_DigitalOutput_Config-%28DUT%29-GBL)| `` |
| `tmStartButtonLight_FlashTime` |`TIME`| `T#500MS` |
| `stStackLight` |[ST_StackLightsWithHorn_Config](ST_StackLightsWithHorn_Config-%28DUT%29-GBL)| `` |

