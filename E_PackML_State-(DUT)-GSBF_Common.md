
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/E_PackML_State.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/E_PackML_State.TcDUT)

# E_PackML_State (ENUM)

## Structure

```mermaid
classDiagram
    class E_PackML_State {
        <<enumeration>>
        Undefined = 0
        Clearing = 1
        Stopped = 2
        Starting = 3
        Idle = 4
        Suspended = 5
        Execute = 6
        Stopping = 7
        Aborting = 8
        Aborted = 9
        Holding = 10
        Held = 11
        Unholding = 12
        Suspending = 13
        Unsuspending = 14
        Resetting = 15
        Completing = 16
        Completed = 17
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_PackML_State enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `Undefined` |``| `0` | Init/Invalid, not a valid PML state |
| `Clearing` |``| `1` |  |
| `Stopped` |``| `2` |  |
| `Starting` |``| `3` |  |
| `Idle` |``| `4` |  |
| `Suspended` |``| `5` |  |
| `Execute` |``| `6` |  |
| `Stopping` |``| `7` |  |
| `Aborting` |``| `8` |  |
| `Aborted` |``| `9` |  |
| `Holding` |``| `10` |  |
| `Held` |``| `11` |  |
| `Unholding` |``| `12` |  |
| `Suspending` |``| `13` |  |
| `Unsuspending` |``| `14` |  |
| `Resetting` |``| `15` |  |
| `Completing` |``| `16` |  |
| `Completed` |``| `17` |  |

## Declaration

```st
{attribute 'qualified_only'}
{attribute 'strict'}
{attribute 'to_string'}
TYPE E_PackML_State :
(
	Undefined			:= 0, // Init/Invalid, not a valid PML state
	Clearing			:= 1,
	Stopped				:= 2,
	Starting			:= 3,
	Idle				:= 4,
	Suspended			:= 5,
	Execute				:= 6,
	Stopping			:= 7,
	Aborting			:= 8,
	Aborted				:= 9,
	Holding				:= 10,
	Held				:= 11,
	Unholding			:= 12,
	Suspending			:= 13,
	Unsuspending		:= 14,
	Resetting			:= 15,
	Completing			:= 16,
	Completed			:= 17
) ;
END_TYPE
```

