
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/AlarmManagement/ProgramError/_DUTs/ST_ProgramError.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/AlarmManagement/ProgramError/_DUTs/ST_ProgramError.TcDUT)

# ST_ProgramError (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_ProgramError {
        T_MaxString sInstancePath
        T_MaxString sMsgVar1
        T_MaxString sMsgVar2
        T_MaxString sMsgVar3
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_ProgramError structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `sInstancePath` |`T_MaxString`| `` |  |
| `sMsgVar1` |`T_MaxString`| `` | 1th aditional alarm variable/text |
| `sMsgVar2` |`T_MaxString`| `` | 2nd aditional alarm variable/text |
| `sMsgVar3` |`T_MaxString`| `` | 3rd aditional alarm variable/text |

## Declaration

```st
(* Struct with all data of an Program error *)
TYPE ST_ProgramError :
STRUCT
	sInstancePath			: T_MaxString;
	sMsgVar1				: T_MaxString;			// 1th aditional alarm variable/text
	sMsgVar2				: T_MaxString;			// 2nd aditional alarm variable/text
	sMsgVar3				: T_MaxString;			// 3rd aditional alarm variable/text

END_STRUCT
END_TYPE
```

