[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/F_bInWindow.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/5_Auxiliary/F_bInWindow.TcPOU)


# F_bInWindow (FUNCTION)



## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)

Function that checks whether actual value (=i_fActValue) is <br>at commanded value (= i_fCmdValue) within the window marging (= i_fWindowSize).<br>Formula: i_fActValue <= i_fCmdValue + (i_fWindowSize / 2.0) AND i_fActValue >= i_fCmdValue - (i_fWindowSize / 2.0)<br>Returns TRUE if in range, FALSE if not.

## Class Diagram
```mermaid
classDiagram
    class F_bInWindow {
        +i_fCmdValue : LREAL
        +i_fActValue : LREAL
        +i_fWindowSize : LREAL
    }
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_fCmdValue` | `LREAL` |  | Commanded value |
| `i_fActValue` | `LREAL` |  | Actual value |
| `i_fWindowSize` | `LREAL` |  | Window size |












