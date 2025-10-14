# F_SeqControl_Status (FUNCTION)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Sequence/F_SeqControl_Status.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Sequence/F_SeqControl_Status.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)

## Class Diagram

```mermaid
classDiagram
    class F_SeqControl_Status {
        +i_rnActSeqStep: REFERENCE TO INT
        +q_bStaFinished: BOOL
        +q_bStaIdle: BOOL
        +q_bStaError: BOOL
    }
```



## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_rnActSeqStep` |`REFERENCE TO INT`| `` |  |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaFinished` |`BOOL`| `` | Generally connected to PackML state &#39;State Complete&#39;; Becomes active when ActSeqStep is (or beyond) E_SeqBase.Ready or E_SeqBase.Error |
| `q_bStaIdle` |`BOOL`| `` | Becomes active when ActSeqStep is E_SeqBase.Idle |
| `q_bStaError` |`BOOL`| `` | Becomes active when ActSeqStep is (or beyond) E_SeqBase.Error |


