[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Sequence/F_bSeqControl_StaFinished.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Sequence/F_bSeqControl_StaFinished.TcPOU)

# F_bSeqControl_StaFinished (FUNCTION)

## Description

Function to translate the sequence state to PackML state 'State Complete'. 
Generally connected to PackML state 'State Complete'; Becomes active when ActSeqStep is (or beyond) Ready or Error
Returns TRUE when i_rnActSeqStep is (or beyond) E_SeqBase.Ready or E_SeqBase.Error

## Declaration

```st
(* Function to translate the sequence state to PackML state 'State Complete'. 
Generally connected to PackML state 'State Complete'; Becomes active when ActSeqStep is (or beyond) Ready or Error
Returns TRUE when i_rnActSeqStep is (or beyond) E_SeqBase.Ready or E_SeqBase.Error*)
{attribute 'obsolete' := 'F_bSeqControl_StaFinished is obsolete use property p_bStaFinished from FB_SeqControl'}
FUNCTION F_bSeqControl_StaFinished : BOOL
VAR_INPUT
	i_rnActSeqStep 			: REFERENCE TO INT;
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_rnActSeqStep` | `REFERENCE TO INT` | `` |  |
