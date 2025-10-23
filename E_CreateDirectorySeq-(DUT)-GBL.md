
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/FileHandling/FB_CreateDirectory/DUTs/E_CreateDirectorySeq.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/FileHandling/FB_CreateDirectory/DUTs/E_CreateDirectorySeq.TcDUT)

# E_CreateDirectorySeq (ENUM)

## Structure

```mermaid
classDiagram
    class E_CreateDirectorySeq {
        &lt;&lt;enumeration&gt;&gt;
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

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `Init` |``| `0` |  |
| `Start` |``| `` |  |
| `CreatePath` |``| `` |  |
| `CreatePathBusy` |``| `` |  |
| `Ready` |``| `10000` |  |
| `Error` |``| `20000` |  |

## Declaration

```st
{attribute &#39;qualified_only&#39;}
{attribute &#39;strict&#39;}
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

