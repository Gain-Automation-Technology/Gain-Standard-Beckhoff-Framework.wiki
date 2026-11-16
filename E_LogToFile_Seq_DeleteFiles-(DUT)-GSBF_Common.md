
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/E_LogToFile_Seq_DeleteFiles.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/E_LogToFile_Seq_DeleteFiles.TcDUT)

# E_LogToFile_Seq_DeleteFiles (ENUM)

## Class Diagram

```mermaid
classDiagram
    class E_LogToFile_Seq_DeleteFiles {
        <<enumeration>>
        Idle = c_nSeqIdle
        Start = c_nSeqStart
        GetFileInfo,
        CheckFileInfo,
        GetNextFile,
        DeleteFile,
        AbortFileSearch,
        Ready = c_nSeqReady
        Error = c_nSeqError
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_LogToFile_Seq_DeleteFiles:::enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `Idle` |``| `c_nSeqIdle` | Idle step, do nothing |
| `Start` |``| `c_nSeqStart` | First step executed after a start osr of the sequence |
| `GetFileInfo,` |``| `` | Read info for current file |
| `CheckFileInfo,` |``| `` | Validate file info against delete criteria |
| `GetNextFile,` |``| `` | Advance to the next file |
| `DeleteFile,` |``| `` | Delete the current file |
| `AbortFileSearch,` |``| `` | Stop search/delete early |
| `Ready` |``| `c_nSeqReady` | Sequence is ready. |
| `Error` |``| `c_nSeqError` | Sequence is in error step. |

