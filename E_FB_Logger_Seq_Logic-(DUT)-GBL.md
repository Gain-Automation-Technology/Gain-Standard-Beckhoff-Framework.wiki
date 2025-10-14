[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Logging/_DUTs/E_FB_Logger_Seq_Logic.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Logging/_DUTs/E_FB_Logger_Seq_Logic.TcDUT)

# E_FB_Logger_Seq_Logic (ENUM)

## Structure

```mermaid
classDiagram
    class E_FB_Logger_Seq_Logic {
        &lt;&lt;enumeration&gt;&gt;
        Idle = c_nSeqIdle,		// Idle step, do nothing
        Start = c_nSeqStart,		// First step executed after a start osr of the sequence
        OpenFile
        WriteToFile
        WriteHeader
        WaitWriteHeader
        WriteData
        WaitWriteData
        ClosingFile
        Ready = c_nSeqReady,		// Sequence is ready.
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_FB_Logger_Seq_Logic enumClass
```

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `Idle` |``| `c_nSeqIdle,		// Idle step, do nothing` |
| `Start` |``| `c_nSeqStart,		// First step executed after a start osr of the sequence` |
| `OpenFile` |``| `` |
| `WriteToFile` |``| `` |
| `WriteHeader` |``| `` |
| `WaitWriteHeader` |``| `` |
| `WriteData` |``| `` |
| `WaitWriteData` |``| `` |
| `ClosingFile` |``| `` |
| `Ready` |``| `c_nSeqReady,		// Sequence is ready.` |
| `Error` |``| `c_nSeqError		// Sequence is in error step.` |

