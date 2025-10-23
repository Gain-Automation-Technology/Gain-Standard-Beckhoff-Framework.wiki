
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/PackML/_DUTs/E_PackML_CntrlCmd.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/PackML/_DUTs/E_PackML_CntrlCmd.TcDUT)

# E_PackML_CntrlCmd (ENUM)

## Structure

```mermaid
classDiagram
    class E_PackML_CntrlCmd {
        &lt;&lt;enumeration&gt;&gt;
        Undefined = 0,  // No PackML command set
        Reset = 1
        Start = 2
        Stop = 3
        Hold = 4
        Unhold = 5
        Suspend = 6
        Unsuspend = 7
        Abort = 8
        Clear = 9
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_PackML_CntrlCmd enumClass
```

## Members

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `Undefined` |``| `0,  // No PackML command set` |  |
| `Reset` |``| `1` |  |
| `Start` |``| `2` |  |
| `Stop` |``| `3` |  |
| `Hold` |``| `4` |  |
| `Unhold` |``| `5` |  |
| `Suspend` |``| `6` |  |
| `Unsuspend` |``| `7` |  |
| `Abort` |``| `8` |  |
| `Clear` |``| `9` |  |
| `Complete` |``| `10` |  |

## Declaration

```st
{attribute &#39;qualified_only&#39;}
{attribute &#39;strict&#39;}
{attribute &#39;to_string&#39;}
TYPE E_PackML_CntrlCmd :
(
	Undefined		:= 0,  // No PackML command set
	Reset			:= 1,
	Start			:= 2,
	Stop			:= 3,
	Hold			:= 4,
	Unhold			:= 5,	
	Suspend			:= 6,
	Unsuspend		:= 7,
	Abort			:= 8,
	Clear			:= 9,
	Complete		:= 10	
) ;
END_TYPE
```

