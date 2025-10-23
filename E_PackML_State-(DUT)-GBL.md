
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/PackML/_DUTs/E_PackML_State.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/PackML/_DUTs/E_PackML_State.TcDUT)

# E_PackML_State (ENUM)

## Structure

```mermaid
classDiagram
    class E_PackML_State {
        &lt;&lt;enumeration&gt;&gt;
        Undefined = 0, // Init/Invalid, not a valid PML state
        Clearing = 1
        Stopped = 2
        Starting = 3
        Idle = 4
        Suspended = 5
        Execute = 6
        Stopping = 7
        Aborting = 8
        Aborted = 9
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_PackML_State enumClass
```

## Members

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `Undefined` |``| `0, // Init/Invalid, not a valid PML state` |  |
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
{attribute &#39;qualified_only&#39;}
{attribute &#39;strict&#39;}
{attribute &#39;to_string&#39;}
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

