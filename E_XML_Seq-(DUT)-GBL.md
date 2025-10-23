
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/XML/E_XML_Seq.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/XML/E_XML_Seq.TcDUT)

# E_XML_Seq (ENUM)

## Structure

```mermaid
classDiagram
    class E_XML_Seq {
        &lt;&lt;enumeration&gt;&gt;
        Init = 0
        Idle
        Read
        ReadDone
        Write
        WriteDone
        Ready
        Error
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_XML_Seq enumClass
```

## Members

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `Init` |``| `0` |  |
| `Idle` |``| `` |  |
| `Read` |``| `` |  |
| `ReadDone` |``| `` |  |
| `Write` |``| `` |  |
| `WriteDone` |``| `` |  |
| `Ready` |``| `` |  |
| `Error` |``| `` |  |

## Declaration

```st
(* Enumeration for FB_XML, Sequence for XML *)
{attribute &#39;qualified_only&#39;}
{attribute &#39;strict&#39;}
{attribute &#39;to_string&#39;}
TYPE E_XML_Seq :
(
	Init := 0,
	Idle,
	Read,
	ReadDone,
	Write,
	WriteDone,
	Ready,
	Error
);
END_TYPE
```

