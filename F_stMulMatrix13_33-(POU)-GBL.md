
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Calc%20Math%20Matrix/F_stMulMatrix13_33.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Calc%20Math%20Matrix/F_stMulMatrix13_33.TcPOU)

# F_stMulMatrix13_33 (FUNCTION)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)
## Class Diagram

```mermaid
classDiagram
    class F_stMulMatrix13_33 {
        +i_stMatrix13 : ST_3DPoint
        +i_afMatrix33 : ARRAY[1..3] OF ARRAY[1..3] OF LREAL
        +s_afTempIn : ARRAY[1..3] OF LREAL
        +s_afTempOut : ARRAY[1..3] OF LREAL
        +s_nLoop1 : INT
        +s_nLoop2 : INT
    }
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_afMatrix33 | Input | ARRAY[1..3] OF ARRAY[1..3] OF LREAL | F_stMulMatrix13_33 |  |
| [i_stMatrix13](ST_3DPoint-%28DUT%29-GBL) | Input | ST_3DPoint | F_stMulMatrix13_33 |  |


## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_stMatrix13` | [ST_3DPoint](ST_3DPoint-%28DUT%29-GBL) | `` |  |
| `i_afMatrix33` | `ARRAY[1..3] OF ARRAY[1..3] OF LREAL` | `` |  |




