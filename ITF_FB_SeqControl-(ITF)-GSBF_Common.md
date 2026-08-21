
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_FB_SeqControl (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Sequence/_DUTs/ITF_FB_SeqControl.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Sequence/_DUTs/ITF_FB_SeqControl.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_FB_SeqControl {
        <<interface>>
        +p_bStaEntry : BOOL
        +p_bStaError : BOOL
        +p_bStaExit : BOOL
        +p_bStaIdle : BOOL
        +p_bStaReady : BOOL
        +p_nActStep : INT
        +p_rstaHistory : REFERENCE TO ARRAY[1..10] OF T_MaxString
        +p_sActStep : T_MaxString
        +p_tmStepTime : TIME
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_FB_SeqControl:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_bStaEntry` | `BOOL` | Entry of step is active, First pc scan a sequencer step is called |
| `p_bStaError` | `BOOL` | Entry of step is active, First pc scan a sequencer step is called |
| `p_bStaExit` | `BOOL` | Exit of a step is active |
| `p_bStaIdle` | `BOOL` | Idle step is active |
| `p_bStaReady` | `BOOL` | Entry of step is active, First pc scan a sequencer step is called |
| `p_nActStep` | `INT` | Active step number |
| `p_rstaHistory` | `REFERENCE TO ARRAY[1..10] OF T_MaxString` | Active step time |
| `p_sActStep` | `T_MaxString` | Active step name |
| `p_tmStepTime` | `TIME` | Active step time |
