[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

# F_PackML_CntrlBitsToCntrlCmd (FUNCTION)

Source: [GSBF_Common/POUs/5_Auxiliary/PackML/F_PackML_CntrlBitsToCntrlCmd.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/PackML/F_PackML_CntrlBitsToCntrlCmd.TcPOU)

## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
| ---- | ---- | -------- | -------------- | ----------- |
| `i_stCntrlBits` | Input | `ST_PackML_CntrlCmdBits` | |  |
| `i_eActState` | Input | `E_PackML_State` | |  |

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
| `i_stCntrlBits` | [ST_PackML_CntrlCmdBits](ST_PackML_CntrlCmdBits-%28DUT%29-GSBF_Common) | `` |  |
| `i_eActState` | [E_PackML_State](E_PackML_State-%28DUT%29-GSBF_Common) | `` |  |
