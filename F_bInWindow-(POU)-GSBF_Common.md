
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/F_bInWindow.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/F_bInWindow.TcPOU)


# F_bInWindow (FUNCTION)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
- [Methods](#methods)

Function that checks whether actual value (=i_fActValue) is 
at commanded value (= i_fCmdValue) within the window marging (= i_fWindowSize).
Formula: i_fActValue <= i_fCmdValue + (i_fWindowSize / 2.0) AND i_fActValue >= i_fCmdValue - (i_fWindowSize / 2.0)
Returns TRUE if in range, FALSE if not.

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
| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_fCmdValue` | `LREAL` | Commanded value |
| `i_fActValue` | `LREAL` | Actual value |
| `i_fWindowSize` | `LREAL` | Window size |






