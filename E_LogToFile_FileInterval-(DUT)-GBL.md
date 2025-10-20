
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Logging/_DUTs/E_LogToFile_FileInterval.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Logging/_DUTs/E_LogToFile_FileInterval.TcDUT)

# E_LogToFile_FileInterval (ENUM)

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `Day` |``| `` |
| `Week` |``| `` |
| `Month` |``| `` |

## Enumeration

```mermaid
classDiagram
    class E_LogToFile_FileInterval {
        +Day = 
        +Week = 
        +Month = 
    }
```

## Values

| Name | Value |
| ---- | ----- |
| `Day` | `` |
| `Week` | `` |
| `Month` | `` |

## Declaration

```st
(* Enum for indicating severity of the log message *)
{attribute &#39;qualified_only&#39;}
{attribute &#39;strict&#39;}
{attribute &#39;to_string&#39;} 
TYPE E_LogToFile_FileInterval :
(
	Day,
	Week,
	Month
);
END_TYPE
```

