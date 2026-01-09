
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/E_LogSeverity.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/E_LogSeverity.TcDUT)

# E_LogSeverity (ENUM)

## Class Diagram

```mermaid
classDiagram
    class E_LogSeverity {
        <<enumeration>>
        None = 0
        Fatal = 1
        Error = 2
        Warn = 3
        Info = 4
        Debug = 5
        Trace = 6
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_LogSeverity:::enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `None` |``| `0` | No logging |
| `Fatal` |``| `1` | Fatal error, system likely unusable |
| `Error` |``| `2` | Error condition |
| `Warn` |``| `3` | Warning condition |
| `Info` |``| `4` | Informational message |
| `Debug` |``| `5` | Debug-level detail |
| `Trace` |``| `6` | Most verbose tracing |

