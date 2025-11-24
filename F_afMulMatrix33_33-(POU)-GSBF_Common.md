
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Calc%20Math%20Matrix/F_afMulMatrix33_33.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Calc%20Math%20Matrix/F_afMulMatrix33_33.TcPOU)


# F_afMulMatrix33_33 (FUNCTION)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
- [Methods](#methods)

This function multiplies an 3x3 matrix with an 3x3 matrix.
Used for positions in X,Y,Z axis.
Return value is the multiplied matrix.

## Class Diagram
```mermaid
classDiagram
    class F_afMulMatrix33_33 {
        +i_afMatrix1 : ARRAY[1..3] OF ARRAY[1..3] OF LREAL
        +i_afMatrix2 : ARRAY[1..3] OF ARRAY[1..3] OF LREAL
    }
```





## Inputs
| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_afMatrix1` | `ARRAY[1..3] OF ARRAY[1..3] OF LREAL` |  |
| `i_afMatrix2` | `ARRAY[1..3] OF ARRAY[1..3] OF LREAL` |  |






