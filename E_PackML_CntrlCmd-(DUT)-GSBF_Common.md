
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/E_PackML_CntrlCmd.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/E_PackML_CntrlCmd.TcDUT)

# E_PackML_CntrlCmd (ENUM)

## Structure

```mermaid
classDiagram
    class E_PackML_CntrlCmd {
        <<enumeration>>
        Undefined = 0
        Reset = 1
        Start = 2
        Stop = 3
        Hold = 4
        Unhold = 5
        Suspend = 6
        Unsuspend = 7
        Abort = 8
        Clear = 9
        Complete = 10
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_PackML_CntrlCmd enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `Undefined` |``| `0` | No PackML command set |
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
{attribute 'qualified_only'}
{attribute 'strict'}
{attribute 'to_string'}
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

