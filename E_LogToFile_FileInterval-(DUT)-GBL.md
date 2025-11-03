
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Logging/_DUTs/E_LogToFile_FileInterval.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Logging/_DUTs/E_LogToFile_FileInterval.TcDUT)

# E_LogToFile_FileInterval (ENUM)

## Structure

```mermaid
classDiagram
    class E_LogToFile_FileInterval {
        &lt;&lt;enumeration&gt;&gt;
        Day
        Week
        Month
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_LogToFile_FileInterval enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `Day` |``| `` |  |
| `Week` |``| `` |  |
| `Month` |``| `` |  |

## Declaration

```st
(* Enum for indicating severity of the log message *)
{attribute 'qualified_only'}
{attribute 'strict'}
{attribute 'to_string'} 
TYPE E_LogToFile_FileInterval :
(
	Day,
	Week,
	Month
);
END_TYPE
```

