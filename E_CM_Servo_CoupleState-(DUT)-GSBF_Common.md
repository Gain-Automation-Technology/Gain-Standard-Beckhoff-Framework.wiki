
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/_DUTs/E_CM_Servo_CoupleState.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/_DUTs/E_CM_Servo_CoupleState.TcDUT)

# E_CM_Servo_CoupleState (ENUM)

## Structure

```mermaid
classDiagram
    class E_CM_Servo_CoupleState {
        <<enumeration>>
        CS_SINGLE = 0
        CS_MASTER = 1
        CS_MASTERSLAVE = 2
        CS_SLAVE = 3
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_CM_Servo_CoupleState enumClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `CS_SINGLE` |``| `0` |  |
| `CS_MASTER` |``| `1` |  |
| `CS_MASTERSLAVE` |``| `2` |  |
| `CS_SLAVE` |``| `3` |  |

## Declaration

```st
(* Enum for CM_Servo_Base, Couple state *)
TYPE E_CM_Servo_CoupleState :
(
	CS_SINGLE := 0,
	CS_MASTER := 1,
	CS_MASTERSLAVE := 2,
	CS_SLAVE := 3
);
END_TYPE
```

