
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/F_sAnyToString.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/F_sAnyToString.TcPOU)

# F_sAnyToString (FUNCTION)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)
## Class Diagram

```mermaid
classDiagram
    class F_sAnyToString {
        +i_xData : ANY
        +s_pByte : POINTER TO BYTE
        +s_pUSINT : POINTER TO USINT
        +s_pInt : POINTER TO INT
        +s_pUInt : POINTER TO UINT
        +s_pUDInt : POINTER TO UDINT
        +s_pSInt : POINTER TO SINT
        +s_pDInt : POINTER TO DINT
        +s_pLInt : POINTER TO LINT
        +s_pULInt : POINTER TO ULINT
        +s_pWord : POINTER TO WORD
        +s_pLWord : POINTER TO LWORD
        +s_pReal : POINTER TO REAL
        +s_pLReal : POINTER TO LREAL
        +s_pDateAndTime : POINTER TO DATE_AND_TIME
        +s_pDate : POINTER TO DATE
        +s_pTime : POINTER TO TIME
        +s_pWString : POINTER TO WSTRING
        +s_pTOD : POINTER TO TOD
        +s_pString : POINTER TO STRING
        +s_string : T_MAXSTRING
        +s_wString : WSTRING
    }
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_xData | Input | ANY | F_sAnyToString | / Input data |


## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_xData` | `ANY` | `` | / Input data |




