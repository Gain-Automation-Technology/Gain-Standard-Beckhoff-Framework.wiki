
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/PackML/F_PackML_CntrlBitsToCntrlCmd.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/PackML/F_PackML_CntrlBitsToCntrlCmd.TcPOU)

# F_PackML_CntrlBitsToCntrlCmd (FUNCTION)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)
## Class Diagram

```mermaid
classDiagram
    class F_PackML_CntrlBitsToCntrlCmd {
        +i_stCntrlBits : ST_PackML_CntrlCmdBits
        +i_eActState : E_PackML_State
    }
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| [i_eActState](E_PackML_State-%28DUT%29-GBL) | Input | E_PackML_State | F_PackML_CntrlBitsToCntrlCmd |  |
| [i_stCntrlBits](ST_PackML_CntrlCmdBits-%28DUT%29-GBL) | Input | ST_PackML_CntrlCmdBits | F_PackML_CntrlBitsToCntrlCmd |  |


## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_stCntrlBits` | [ST_PackML_CntrlCmdBits](ST_PackML_CntrlCmdBits-%28DUT%29-GBL) | `` |  |
| `i_eActState` | [E_PackML_State](E_PackML_State-%28DUT%29-GBL) | `` |  |




