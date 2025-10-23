
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Logging/_DUTs/E_LogToFile_Seq_DeleteFiles.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Logging/_DUTs/E_LogToFile_Seq_DeleteFiles.TcDUT)

# E_LogToFile_Seq_DeleteFiles (ENUM)

## Structure

```mermaid
classDiagram
    class E_LogToFile_Seq_DeleteFiles {
        &lt;&lt;enumeration&gt;&gt;
        Idle = c_nSeqIdle
        Start = c_nSeqStart
        GetFileInfo
        CheckFileInfo
        GetNextFile
        DeleteFile
        AbortFileSearch
        Ready = c_nSeqReady
        Error = c_nSeqError
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_LogToFile_Seq_DeleteFiles enumClass
```

## Members

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `Idle` |``| `c_nSeqIdle` |  |
| `Start` |``| `c_nSeqStart` |  |
| `GetFileInfo` |``| `` |  |
| `CheckFileInfo` |``| `` |  |
| `GetNextFile` |``| `` |  |
| `DeleteFile` |``| `` |  |
| `AbortFileSearch` |``| `` |  |
| `Ready` |``| `c_nSeqReady` |  |
| `Error` |``| `c_nSeqError` |  |

## Declaration

```st
(* Enum for indicating severity of the log message *)
{attribute &#39;qualified_only&#39;}
{attribute &#39;strict&#39;}
{attribute &#39;to_string&#39;} 
TYPE E_LogToFile_Seq_DeleteFiles :
(
	Idle	:= c_nSeqIdle,
	Start	:= c_nSeqStart,
	
	GetFileInfo,
	CheckFileInfo,
	GetNextFile,
	
	DeleteFile,
	
	AbortFileSearch,
	
	Ready	:= c_nSeqReady,
	Error	:= c_nSeqError
);
END_TYPE
```

