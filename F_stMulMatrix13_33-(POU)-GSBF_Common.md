
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Calc%20Math%20Matrix/F_stMulMatrix13_33.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Calc%20Math%20Matrix/F_stMulMatrix13_33.TcPOU)


# F_stMulMatrix13_33 (FUNCTION)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)

This function multiplies an 1x3 matrix with an 3x3 matrix.<br>Returns the multiplied 1x3 matrix.

## Class Diagram
```mermaid
classDiagram
    class F_stMulMatrix13_33 {
        +i_stMatrix13 : ST_3DPoint
        +i_afMatrix33 : ARRAY[1..3] OF ARRAY[1..3] OF LREAL
    }
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_stMatrix13` | `ST_3DPoint` |  | Matrix 13 |
| `i_afMatrix33` | `ARRAY[1..3] OF ARRAY[1..3] OF LREAL` |  | Matrix 33 |












