
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Logging/_DUTs/E_LogSeverity.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Logging/_DUTs/E_LogSeverity.TcDUT)

# E_LogSeverity (ENUM)

## Structure

```mermaid
classDiagram
    class E_LogSeverity {
        &lt;&lt;enumeration&gt;&gt;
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
    class E_LogSeverity enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `None` |``| `0` |  |
| `Fatal` |``| `1` |  |
| `Error` |``| `2` |  |
| `Warn` |``| `3` |  |
| `Info` |``| `4` |  |
| `Debug` |``| `5` |  |
| `Trace` |``| `6` |  |

## Declaration

```st
(* Enum for indicating severity of the log message *)
{attribute 'qualified_only'}
{attribute 'strict'}
{attribute 'to_string'} 
TYPE E_LogSeverity :
(
	None	:= 0,
	Fatal	:= 1,
	Error	:= 2,
	Warn	:= 3,
	Info	:= 4,
	Debug	:= 5,
	Trace	:= 6
);
END_TYPE
```

