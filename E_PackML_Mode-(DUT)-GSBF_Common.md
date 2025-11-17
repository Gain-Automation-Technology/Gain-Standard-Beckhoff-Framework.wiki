
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/E_PackML_Mode.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/E_PackML_Mode.TcDUT)

# E_PackML_Mode (ENUM)

## Structure

```mermaid
classDiagram
    class E_PackML_Mode {
        <<enumeration>>
        Undefined = 0
        Production = 1
        Maintenance = 2
        Manual = 3
        UserMode1 = 4
        UserMode2 = 5
        UserMode3 = 6
        UserMode4 = 7
        UserMode5 = 8
        UserMode6 = 9
        UserMode7 = 10
        UserMode8 = 11
        UserMode9 = 12
        UserMode10 = 13
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_PackML_Mode enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `Undefined` |``| `0` | Init/Invalid, not a valid PML mode |
| `Production` |``| `1` |  |
| `Maintenance` |``| `2` |  |
| `Manual` |``| `3` |  |
| `UserMode1` |``| `4` |  |
| `UserMode2` |``| `5` |  |
| `UserMode3` |``| `6` |  |
| `UserMode4` |``| `7` |  |
| `UserMode5` |``| `8` |  |
| `UserMode6` |``| `9` |  |
| `UserMode7` |``| `10` |  |
| `UserMode8` |``| `11` |  |
| `UserMode9` |``| `12` |  |
| `UserMode10` |``| `13` |  |

## Declaration

```st
{attribute 'qualified_only'}
{attribute 'strict'}
{attribute 'to_string'}
TYPE E_PackML_Mode:
(
	Undefined		:= 0,	// Init/Invalid, not a valid PML mode
    Production		:= 1,
    Maintenance		:= 2,
    Manual			:= 3,
    UserMode1		:= 4,
    UserMode2		:= 5,
    UserMode3		:= 6,
    UserMode4		:= 7,
    UserMode5		:= 8,
    UserMode6		:= 9,
    UserMode7		:= 10,
    UserMode8		:= 11,
    UserMode9		:= 12,
    UserMode10		:= 13
) ;
END_TYPE
```

