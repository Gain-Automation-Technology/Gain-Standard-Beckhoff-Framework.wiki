[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/PARAMs/Param_EtherCatDiagnostics.TcGVL](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/PARAMs/Param_EtherCatDiagnostics.TcGVL)


# Param_EtherCatDiagnostics (PARAM)

## Class Diagram

```mermaid
classDiagram
    class Param_EtherCatDiagnostics {
        <<GVL Parameters>>
        UINT c_nMaxNumberOfEtherCatMasters = 10
        UINT c_nMaxNumberOfEtherCatSlaves = 100
    }

    %% Styling
    classDef paramClass fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    class Param_EtherCatDiagnostics:::paramClass
```

## Variables

| Name | Type | Init | Description | Used By |
| ---- | ---- | ---- | ----------- | ------- |
| `c_nMaxNumberOfEtherCatMasters` |`UINT`| `10` | Maximum number of etherCAT masters in hardware configuration |-|
| `c_nMaxNumberOfEtherCatSlaves` |`UINT`| `100` | Maximum number of slaves for each EtherCat master |-|

