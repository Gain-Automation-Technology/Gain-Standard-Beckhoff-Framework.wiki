
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/E_LogToFile_FileInterval.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Logging/_DUTs/E_LogToFile_FileInterval.TcDUT)

# E_LogToFile_FileInterval (ENUM)

## Structure

```mermaid
classDiagram
    class E_LogToFile_FileInterval {
        <<enumeration>>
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

