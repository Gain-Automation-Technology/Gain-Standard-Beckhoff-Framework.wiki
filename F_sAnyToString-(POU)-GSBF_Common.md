[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# F_sAnyToString (FUNCTION)

Source: [GSBF_Common/POUs/5_Auxiliary/F_sAnyToString.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/F_sAnyToString.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_xData` | Input | `ANY` | | / Input data |

## Description

/ Converts value of input data to string, where the input type can be any of
/ the standard data types.

## Declaration

```st
/// Converts value of input data to string, where the input type can be any of 
/// the standard data types.
FUNCTION F_sAnyToString : T_MAXSTRING
VAR_INPUT
  /// Input data
  i_xData 			: ANY;
END_VAR
VAR
  s_pByte 			: POINTER TO BYTE;
  s_pUSINT 			: POINTER TO USINT;
  s_pInt 			: POINTER TO INT;
  s_pUInt 			: POINTER TO UINT;
  s_pUDInt 			: POINTER TO UDINT;
  s_pSInt 			: POINTER TO SINT;
  s_pDInt 			: POINTER TO DINT;
  s_pLInt 			: POINTER TO LINT;
  s_pULInt 			: POINTER TO ULINT;
  s_pWord 			: POINTER TO WORD;
  s_pLWord 			: POINTER TO LWORD;
  s_pReal 			: POINTER TO REAL;
  s_pLReal 			: POINTER TO LREAL;
  s_pDateAndTime 	: POINTER TO DATE_AND_TIME;
  s_pDate 			: POINTER TO DATE;
  s_pTime 			: POINTER TO TIME;
  s_pWString 		: POINTER TO WSTRING;
  s_pTOD 			: POINTER TO TOD;
  s_pString 		: POINTER TO STRING;
  s_string 			: T_MAXSTRING;
  s_wString 		: WSTRING;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_xData` | `ANY` | `` | / Input data |

## Locals

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `s_pByte` | `POINTER TO BYTE` | `` |  |
| `s_pUSINT` | `POINTER TO USINT` | `` |  |
| `s_pInt` | `POINTER TO INT` | `` |  |
| `s_pUInt` | `POINTER TO UINT` | `` |  |
| `s_pUDInt` | `POINTER TO UDINT` | `` |  |
| `s_pSInt` | `POINTER TO SINT` | `` |  |
| `s_pDInt` | `POINTER TO DINT` | `` |  |
| `s_pLInt` | `POINTER TO LINT` | `` |  |
| `s_pULInt` | `POINTER TO ULINT` | `` |  |
| `s_pWord` | `POINTER TO WORD` | `` |  |
| `s_pLWord` | `POINTER TO LWORD` | `` |  |
| `s_pReal` | `POINTER TO REAL` | `` |  |
| `s_pLReal` | `POINTER TO LREAL` | `` |  |
| `s_pDateAndTime` | `POINTER TO DATE_AND_TIME` | `` |  |
| `s_pDate` | `POINTER TO DATE` | `` |  |
| `s_pTime` | `POINTER TO TIME` | `` |  |
| `s_pWString` | `POINTER TO WSTRING` | `` |  |
| `s_pTOD` | `POINTER TO TOD` | `` |  |
| `s_pString` | `POINTER TO STRING` | `` |  |
| `s_string` | `T_MAXSTRING` | `` |  |
| `s_wString` | `WSTRING` | `` |  |
