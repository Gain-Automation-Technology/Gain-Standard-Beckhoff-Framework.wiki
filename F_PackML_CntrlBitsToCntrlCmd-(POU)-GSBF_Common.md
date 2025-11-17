
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/PackML/F_PackML_CntrlBitsToCntrlCmd.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/PackML/F_PackML_CntrlBitsToCntrlCmd.TcPOU)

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
| [i_eActState](E_PackML_State-%28DUT%29-GSBF_Common) | Input | E_PackML_State | F_PackML_CntrlBitsToCntrlCmd |  |
| [i_stCntrlBits](ST_PackML_CntrlCmdBits-%28DUT%29-GSBF_Common) | Input | ST_PackML_CntrlCmdBits | F_PackML_CntrlBitsToCntrlCmd |  |


## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_stCntrlBits` | [ST_PackML_CntrlCmdBits](ST_PackML_CntrlCmdBits-%28DUT%29-GSBF_Common) |  |
| `i_eActState` | [E_PackML_State](E_PackML_State-%28DUT%29-GSBF_Common) |  |





