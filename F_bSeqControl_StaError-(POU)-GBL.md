[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Sequence/F_bSeqControl_StaError.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Sequence/F_bSeqControl_StaError.TcPOU)

# F_bSeqControl_StaError (FUNCTION)

## Description

Function to translate the sequence state to an Error state. 
Returns TRUE when i_rnActSeqStep is (or beyond) E_SeqBase.Error

## Declaration

```st
(* Function to translate the sequence state to an Error state. 
Returns TRUE when i_rnActSeqStep is (or beyond) E_SeqBase.Error*)
{attribute 'obsolete' := 'F_bSeqControl_StaError is obsolete use property p_bStaError from FB_SeqControl'}
FUNCTION F_bSeqControl_StaError : BOOL
VAR_INPUT
	i_rnActSeqStep 			: REFERENCE TO INT;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_rnActSeqStep` | `REFERENCE TO INT` | `` |  |
