[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/PackML/F_PackML_CntrlBitsToCntrlCmd.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/PackML/F_PackML_CntrlBitsToCntrlCmd.TcPOU)

# F_PackML_CntrlBitsToCntrlCmd (FUNCTION)

## Class Diagram

```mermaid
classDiagram
    class F_PackML_CntrlBitsToCntrlCmd {
        +i_stCntrlBits
        +i_eActState
    }
```

## Total Members Overview

| Name | Type | Member Type | Description |
| ---- | ---- | ----------- | ----------- |
| `i_stCntrlBits` |`ST_PackML_CntrlCmdBits`| Input |  |
| `i_eActState` |`E_PackML_State`| Input |  |

## Declaration

```st
FUNCTION F_PackML_CntrlBitsToCntrlCmd : E_PackML_CntrlCmd
VAR_INPUT
	i_stCntrlBits		: ST_PackML_CntrlCmdBits;
	i_eActState			: E_PackML_State;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_stCntrlBits` | [ST_PackML_CntrlCmdBits](ST_PackML_CntrlCmdBits-%28DUT%29-GBL) | `` |  |
| `i_eActState` | [E_PackML_State](E_PackML_State-%28DUT%29-GBL) | `` |  |
