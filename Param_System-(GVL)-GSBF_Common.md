[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/PARAMs/Param_System.TcGVL](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/PARAMs/Param_System.TcGVL)


# Param_System (PARAM)

## Class Diagram

```mermaid
classDiagram
    class Param_System {
        <<GVL Parameters>>
        UINT c_nMaxNrOfProgramErrors = 10
        UINT c_nMaxNrOfChilds = 100
        BOOL c_bEnableLinkChecks = FALSE
        BOOL c_bEnablePopupAtProgrammError = FALSE
    }

    %% Styling
    classDef paramClass fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    class Param_System:::paramClass
```

## Variables

| Name | Type | Init | Description | Used By |
| ---- | ---- | ---- | ----------- | ------- |
| `c_nMaxNrOfProgramErrors` |`UINT`| `10` | Maximum number of program errors written to the log-file |-|
| `c_nMaxNrOfChilds` |`UINT`| `100` | Maximum number of child each function block can have |-|
| `c_bEnableLinkChecks` |`BOOL`| `FALSE` | Enable programm errors at missing hardware links |-|
| `c_bEnablePopupAtProgrammError` |`BOOL`| `FALSE` | Show a Twincat popup at a programm error |-|

