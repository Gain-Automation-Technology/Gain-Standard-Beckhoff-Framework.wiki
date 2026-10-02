[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/PARAMs/Param_Machine.TcGVL](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/PARAMs/Param_Machine.TcGVL)


# Param_Machine (PARAM)

## Class Diagram

```mermaid
classDiagram
    class Param_Machine {
        <<GVL Parameters>>
        BOOL c_bIOLoggerEnable = FALSE
    }

    %% Styling
    classDef paramClass fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    class Param_Machine:::paramClass
```

## Variables

| Name | Type | Init | Description | Used By |
| ---- | ---- | ---- | ----------- | ------- |
| `c_bIOLoggerEnable` |`BOOL`| `FALSE` | Write data of digital and analoge IO to the logger |-|

