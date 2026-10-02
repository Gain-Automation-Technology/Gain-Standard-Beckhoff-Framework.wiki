[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Ethercat/_Config/ITF_FB_EtherCatMasterDiag_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/5_Auxiliary/Ethercat/_Config/ITF_FB_EtherCatMasterDiag_Config.TcIO)


# ITF_FB_EtherCatMasterDiag_Config (ITF)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_FB_EtherCatMasterDiag_Config {
        <<interface>>
        +p_itfCfgAlmMasterEtherCat : ITF_AlarmHandler_Config
        +p_itfCfgAlmSlaveEtherCat : ITF_AlarmHandler_Config
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_FB_EtherCatMasterDiag_Config:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_itfCfgAlmMasterEtherCat` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | Get/Set configuration |
| `p_itfCfgAlmSlaveEtherCat` | [ITF_AlarmHandler_Config](ITF_AlarmHandler_Config-%28ITF%29-GSBF_Common) | Get/Set configuration |
