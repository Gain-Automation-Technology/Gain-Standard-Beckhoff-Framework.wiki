[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Sequence/F_SeqControl_Status.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Sequence/F_SeqControl_Status.TcPOU)

# F_SeqControl_Status (FUNCTION)

## Description

Function to translate the sequence state to 3 states. These states can be used for PackML or to signal the sequence state to another function.

## Declaration

```st
(* Function to translate the sequence state to 3 states. These states can be used for PackML or to signal the sequence state to another function.*)
{attribute 'obsolete' := 'F_SeqControl_Status is obsolete use property p_bStaError, p_bStaFinished, p_bStaIdle from FB_SeqControl'}
FUNCTION F_SeqControl_Status
VAR_INPUT
	i_rnActSeqStep 			: REFERENCE TO INT;
END_VAR
VAR_OUTPUT
	q_bStaFinished 			: BOOL;	// Generally connected to PackML state 'State Complete'; Becomes active when ActSeqStep is (or beyond) E_SeqBase.Ready or E_SeqBase.Error
	q_bStaIdle 				: BOOL;	// Becomes active when ActSeqStep is E_SeqBase.Idle
	q_bStaError 			: BOOL;	// Becomes active when ActSeqStep is (or beyond) E_SeqBase.Error
END_VAR
```

## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_rnActSeqStep` | `REFERENCE TO INT` | `` |  |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaFinished` | `BOOL` | `` | Generally connected to PackML state 'State Complete'; Becomes active when ActSeqStep is (or beyond) E_SeqBase.Ready or E_SeqBase.Error |
| `q_bStaIdle` | `BOOL` | `` | Becomes active when ActSeqStep is E_SeqBase.Idle |
| `q_bStaError` | `BOOL` | `` | Becomes active when ActSeqStep is (or beyond) E_SeqBase.Error |
