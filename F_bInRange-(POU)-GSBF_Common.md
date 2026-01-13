
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/F_bInRange.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/F_bInRange.TcPOU)


# F_bInRange (FUNCTION)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)

Function that checks whether i_fVar is between (in range of) i_fMin and i_fMax.<br>Returns TRUE if in range, FALSE if not or if range invalid.

## Class Diagram
```mermaid
classDiagram
    class F_bInRange {
        +i_fMin : LREAL
        +i_fMax : LREAL
        +i_fVar : LREAL
    }
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_fMin` | `LREAL` |  | Minimum value |
| `i_fMax` | `LREAL` |  | Maximum value |
| `i_fVar` | `LREAL` |  | Given value |












