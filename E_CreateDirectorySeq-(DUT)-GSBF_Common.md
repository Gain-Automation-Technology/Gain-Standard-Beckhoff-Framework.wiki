
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/FileHandling/FB_CreateDirectory/DUTs/E_CreateDirectorySeq.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/FileHandling/FB_CreateDirectory/DUTs/E_CreateDirectorySeq.TcDUT)

# E_CreateDirectorySeq (ENUM)

## Structure

```mermaid
classDiagram
    class E_CreateDirectorySeq {
        <<enumeration>>
        Init = 0
        Start
        CreatePath
        CreatePathBusy
        Ready = 10000
        Error = 20000
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_CreateDirectorySeq enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `Init` |``| `0` |  |
| `Start` |``| `` |  |
| `CreatePath` |``| `` |  |
| `CreatePathBusy` |``| `` |  |
| `Ready` |``| `10000` |  |
| `Error` |``| `20000` |  |

## Declaration

```st
{attribute 'qualified_only'}
{attribute 'strict'}
TYPE E_CreateDirectorySeq :
(
	Init := 0,
	Start,

	CreatePath,
	CreatePathBusy,
	
	Ready			:= 10000,
	Error			:= 20000
);
END_TYPE
```

