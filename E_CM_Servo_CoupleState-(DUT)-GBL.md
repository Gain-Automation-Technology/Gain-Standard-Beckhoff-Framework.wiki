
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/_DUTs/E_CM_Servo_CoupleState.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motion/_DUTs/E_CM_Servo_CoupleState.TcDUT)

# E_CM_Servo_CoupleState (ENUM)

## Members

| Name | Type | Init |
| ---- | ---- | ---- |
| `CS_SINGLE` |``| `0` |
| `CS_MASTER` |``| `1` |
| `CS_MASTERSLAVE` |``| `2` |
| `CS_SLAVE` |``| `3` |

## Enumeration

```mermaid
classDiagram
    class E_CM_Servo_CoupleState {
        +CS_SINGLE = 0
        +CS_MASTER = 1
        +CS_MASTERSLAVE = 2
        +CS_SLAVE = 3
    }
```

## Values

| Name | Value |
| ---- | ----- |
| `CS_SINGLE` | `0` |
| `CS_MASTER` | `1` |
| `CS_MASTERSLAVE` | `2` |
| `CS_SLAVE` | `3` |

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

