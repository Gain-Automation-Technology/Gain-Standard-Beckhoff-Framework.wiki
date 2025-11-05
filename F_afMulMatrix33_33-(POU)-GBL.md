
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Calc%20Math%20Matrix/F_afMulMatrix33_33.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Calc%20Math%20Matrix/F_afMulMatrix33_33.TcPOU)

# F_afMulMatrix33_33 (FUNCTION)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)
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

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_afMatrix1` | `ARRAY[1..3] OF ARRAY[1..3] OF LREAL` | `` |  |
| `i_afMatrix2` | `ARRAY[1..3] OF ARRAY[1..3] OF LREAL` | `` |  |




