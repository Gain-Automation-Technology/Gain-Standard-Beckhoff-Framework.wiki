[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/E_FB_Logger_Seq_Logic.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/E_FB_Logger_Seq_Logic.TcDUT)


# E_FB_Logger_Seq_Logic (ENUM)


## Class Diagram

```mermaid
classDiagram
    class E_FB_Logger_Seq_Logic {
        <<enumeration>>
        Idle = c_nSeqIdle
        Start = c_nSeqStart
        Init
        OpenFile
        WriteToFile
        WriteHeader
        WaitWriteHeader
        WriteData
        WaitWriteData
        ClosingFile
        Ready = c_nSeqReady
        Error = c_nSeqError
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_FB_Logger_Seq_Logic:::enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `Idle` |``| `c_nSeqIdle` | Idle step, do nothing |
| `Start` |``| `c_nSeqStart` | First step executed after a start osr of the sequence |
| `Init` |``| `` | Initialize logger state and buffers |
| `OpenFile` |``| `` | Open the log file for writing |
| `WriteToFile` |``| `` | Decide what to write (header/data) |
| `WriteHeader` |``| `` | Write header line(s) to file |
| `WaitWriteHeader` |``| `` | Wait until header write completes |
| `WriteData` |``| `` | Write log data to file |
| `WaitWriteData` |``| `` | Wait until data write completes |
| `ClosingFile` |``| `` | Close the log file |
| `Ready` |``| `c_nSeqReady` | Sequence is ready. |
| `Error` |``| `c_nSeqError` | Sequence is in error step. |

