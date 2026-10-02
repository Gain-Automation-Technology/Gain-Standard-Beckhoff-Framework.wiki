[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/E_PackML_State.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/5_Auxiliary/PackML/_DUTs/E_PackML_State.TcDUT)


# E_PackML_State (ENUM)


## Class Diagram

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
    class E_PackML_State:::enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `Undefined` |``| `0` | Init/Invalid, not a valid PML state |
| `Clearing` |``| `1` | Clearing state |
| `Stopped` |``| `2` | Stopped state |
| `Starting` |``| `3` | Transition to Execute |
| `Idle` |``| `4` | Idle/ready state |
| `Suspended` |``| `5` | Suspended state |
| `Execute` |``| `6` | Executing/running state |
| `Stopping` |``| `7` | Transition to Stopped |
| `Aborting` |``| `8` | Transition to Aborted |
| `Aborted` |``| `9` | Aborted state |
| `Holding` |``| `10` | Transition to Held |
| `Held` |``| `11` | Held (paused) state |
| `Unholding` |``| `12` | Transition from Held to Execute |
| `Suspending` |``| `13` | Transition to Suspended |
| `Unsuspending` |``| `14` | Transition from Suspended to Execute |
| `Resetting` |``| `15` | Transition to Idle |
| `Completing` |``| `16` | Transition to Completed |
| `Completed` |``| `17` | Completed state |

