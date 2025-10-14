[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/AlarmManagement/AlarmCollector/_DUTs/ST_AlarmCollectedState.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/AlarmManagement/AlarmCollector/_DUTs/ST_AlarmCollectedState.TcDUT)

# ST_AlarmCollectedState (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_AlarmCollectedState {
        ST_AlarmCollector_ActionStates stHandlers
        ST_AlarmCollector_ActionStates stChildCollectors
        ST_AlarmCollector_ActionStates stChildCollectorsSubstituted
        ST_AlarmCollector_ActionStates stCombined
        ST_AlarmCollector_ActionStates stCombinedSubstituted
        ST_AlarmCollector_ActionStates stCombinedPackML
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_AlarmCollectedState structClass
```

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `stHandlers` |[ST_AlarmCollector_ActionStates](ST_AlarmCollector_ActionStates-%28DUT%29-GBL)| `` |
| `stChildCollectors` |[ST_AlarmCollector_ActionStates](ST_AlarmCollector_ActionStates-%28DUT%29-GBL)| `` |
| `stChildCollectorsSubstituted` |[ST_AlarmCollector_ActionStates](ST_AlarmCollector_ActionStates-%28DUT%29-GBL)| `` |
| `stCombined` |[ST_AlarmCollector_ActionStates](ST_AlarmCollector_ActionStates-%28DUT%29-GBL)| `` |
| `stCombinedSubstituted` |[ST_AlarmCollector_ActionStates](ST_AlarmCollector_ActionStates-%28DUT%29-GBL)| `` |
| `stCombinedPackML` |[ST_AlarmCollector_ActionStates](ST_AlarmCollector_ActionStates-%28DUT%29-GBL)| `` |

