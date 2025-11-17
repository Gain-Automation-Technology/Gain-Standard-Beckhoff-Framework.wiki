
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Calc%20Math%20Matrix/F_afMulMatrix33_33.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Calc%20Math%20Matrix/F_afMulMatrix33_33.TcPOU)

# F_afMulMatrix33_33 (FUNCTION)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Locals](#locals)
## Class Diagram

```mermaid
classDiagram
    class F_afMulMatrix33_33 {
        +i_afMatrix1 : ARRAY[1..3] OF ARRAY[1..3] OF LREAL
        +i_afMatrix2 : ARRAY[1..3] OF ARRAY[1..3] OF LREAL
        +s_afTempOut : ARRAY[1..3] OF ARRAY[1..3] OF LREAL
        +s_nLoop1 : INT
        +s_nLoop2 : INT
        +s_nLoop3 : INT
    }
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_afMatrix1 | Input | ARRAY[1..3] OF ARRAY[1..3] OF LREAL | F_afMulMatrix33_33 |  |
| i_afMatrix2 | Input | ARRAY[1..3] OF ARRAY[1..3] OF LREAL | F_afMulMatrix33_33 |  |


## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_afMatrix1` | `ARRAY[1..3] OF ARRAY[1..3] OF LREAL` |  |
| `i_afMatrix2` | `ARRAY[1..3] OF ARRAY[1..3] OF LREAL` |  |



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_afTempOut` | `ARRAY[1..3] OF ARRAY[1..3] OF LREAL` |  |
| `s_nLoop1` | `INT` |  |
| `s_nLoop2` | `INT` |  |
| `s_nLoop3` | `INT` |  |



