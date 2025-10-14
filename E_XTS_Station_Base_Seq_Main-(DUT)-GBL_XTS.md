[Home](Home) · [Data Types](Data-Types) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Station/DUTs/E_XTS_Station_Base_Seq_Main.TcDUT](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Station/DUTs/E_XTS_Station_Base_Seq_Main.TcDUT)

# E_XTS_Station_Base_Seq_Main (ENUM)

## Structure

```mermaid
classDiagram
    class E_XTS_Station_Base_Seq_Main {
        &lt;&lt;enumeration&gt;&gt;
        Idle = c_nSeqIdle,		// Idle step, do nothing
        Start = c_nSeqStart,		// First step executed after a reset of the sequence
        StartMove2Position
        StartMove2PositionBusy
        StartMove2PositionReverse
        StartMove2PositionReverseBusy
        Ready = c_nSeqReady,	// Module is ready, ready step is only executed once
        Error = c_nSeqError	// Module has an error, error step is only executed once
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_XTS_Station_Base_Seq_Main enumClass
```

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `Idle` |``| `c_nSeqIdle,		// Idle step, do nothing` |
| `Start` |``| `c_nSeqStart,		// First step executed after a reset of the sequence` |
| `StartMove2Position` |``| `` |
| `StartMove2PositionBusy` |``| `` |
| `StartMove2PositionReverse` |``| `` |
| `StartMove2PositionReverseBusy` |``| `` |
| `Ready` |``| `c_nSeqReady,	// Module is ready, ready step is only executed once` |
| `Error` |``| `c_nSeqError	// Module has an error, error step is only executed once` |

