[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# F_afMulMatrix33_33 (FUNCTION)

Source: [GSBF_Common/POUs/5_Auxiliary/Calc%20Math%20Matrix/F_afMulMatrix33_33.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Calc%20Math%20Matrix/F_afMulMatrix33_33.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_afMatrix1` | Input | `ARRAY[1..3] OF ARRAY[1..3] OF LREAL` | |  |
| `i_afMatrix2` | Input | `ARRAY[1..3] OF ARRAY[1..3] OF LREAL` | |  |

## Description

This function multiplies an 3x3 matrix with an 3x3 matrix.
Used for positions in X,Y,Z axis.
Return value is the multiplied matrix.

## Declaration

```st
(* This function multiplies an 3x3 matrix with an 3x3 matrix.
Used for positions in X,Y,Z axis.
Return value is the multiplied matrix. *)
FUNCTION F_afMulMatrix33_33 : ARRAY[1..3] OF ARRAY[1..3] OF LREAL;
VAR_INPUT
	i_afMatrix1	: ARRAY[1..3] OF ARRAY[1..3] OF LREAL;
	i_afMatrix2	: ARRAY[1..3] OF ARRAY[1..3] OF LREAL;
END_VAR
VAR
	s_afTempOut	: ARRAY[1..3] OF ARRAY[1..3] OF LREAL;
	s_nLoop1	: INT;
	s_nLoop2	: INT;
	s_nLoop3	: INT;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_afMatrix1` | `ARRAY[1..3] OF ARRAY[1..3] OF LREAL` | `` |  |
| `i_afMatrix2` | `ARRAY[1..3] OF ARRAY[1..3] OF LREAL` | `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_afTempOut` | `ARRAY[1..3] OF ARRAY[1..3] OF LREAL` | `` |  |
| `s_nLoop1` | `INT` | `` |  |
| `s_nLoop2` | `INT` | `` |  |
| `s_nLoop3` | `INT` | `` |  |
