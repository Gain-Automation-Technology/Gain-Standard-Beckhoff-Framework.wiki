
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/XML/E_XML_Seq.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/XML/E_XML_Seq.TcDUT)

# E_XML_Seq (ENUM)

## Class Diagram

```mermaid
classDiagram
    class E_XML_Seq {
        <<enumeration>>
        Init = 0
        Idle,
        Read,
        ReadDone,
        Write,
        WriteDone,
        Ready,
        Error
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_XML_Seq:::enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `Init` |``| `0` | Initialize sequence state |
| `Idle,` |``| `` | Idle, waiting for request |
| `Read,` |``| `` | Start/read XML |
| `ReadDone,` |``| `` | Read completed |
| `Write,` |``| `` | Start/write XML |
| `WriteDone,` |``| `` | Write completed |
| `Ready,` |``| `` | Sequence completed successfully |
| `Error` |``| `` | Sequence completed with error |

