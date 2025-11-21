[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# F_stMulMatrix13_33 (FUNCTION)

Source: [GSBF_Common/POUs/5_Auxiliary/Calc%20Math%20Matrix/F_stMulMatrix13_33.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Calc%20Math%20Matrix/F_stMulMatrix13_33.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_stMatrix13` | Input | `ST_3DPoint` | |  |
| `i_afMatrix33` | Input | `ARRAY[1..3] OF ARRAY[1..3] OF LREAL` | |  |

## Description

This function multiplies an 1x3 matrix with an 3x3 matrix.
Returns the multiplied 1x3 matrix.

## Declaration

```st
(*This function multiplies an 1x3 matrix with an 3x3 matrix.
Returns the multiplied 1x3 matrix. *)
FUNCTION F_stMulMatrix13_33 : ST_3DPoint
VAR_INPUT
	i_stMatrix13	: ST_3DPoint;
	i_afMatrix33	: ARRAY[1..3] OF ARRAY[1..3] OF LREAL;
END_VAR
VAR
	s_afTempIn	: ARRAY[1..3] OF LREAL;
	s_afTempOut	: ARRAY[1..3] OF LREAL;
	s_nLoop1	: INT;
	s_nLoop2	: INT;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_stMatrix13` | [ST_3DPoint](ST_3DPoint-%28DUT%29-GSBF_Common) | `` |  |
| `i_afMatrix33` | `ARRAY[1..3] OF ARRAY[1..3] OF LREAL` | `` |  |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_afTempIn` | `ARRAY[1..3] OF LREAL` | `` |  |
| `s_afTempOut` | `ARRAY[1..3] OF LREAL` | `` |  |
| `s_nLoop1` | `INT` | `` |  |
| `s_nLoop2` | `INT` | `` |  |
