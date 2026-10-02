[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/_Alarms/ITF_FB_EtherCatMasterDiag_Alarms.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/5_Auxiliary/Ethercat/_Alarms/ITF_FB_EtherCatMasterDiag_Alarms.TcIO)


# ITF_FB_EtherCatMasterDiag_Alarms (ITF)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_FB_EtherCatMasterDiag_Alarms {
        <<interface>>
        +p_itfAlmMasterEtherCat : ITF_AlarmHandler
        +p_itfAlmSlaveEtherCat : ITF_AlarmHandler
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_FB_EtherCatMasterDiag_Alarms:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_itfAlmMasterEtherCat` | [ITF_AlarmHandler](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Get Alarm |
| `p_itfAlmSlaveEtherCat` | [ITF_AlarmHandler](ITF_AlarmHandler-%28ITF%29-GSBF_Common) | Get Alarm |
