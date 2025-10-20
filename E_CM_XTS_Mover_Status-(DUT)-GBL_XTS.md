
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL_XTS Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/4_Control_Modules/CM_XTS_Mover/DUTs/E_CM_XTS_Mover_Status.TcDUT](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/4_Control_Modules/CM_XTS_Mover/DUTs/E_CM_XTS_Mover_Status.TcDUT)

# E_CM_XTS_Mover_Status (ALIAS)

## Enumeration

```mermaid
classDiagram
    class E_CM_XTS_Mover_Status {
        +NoStationOrDestination = 0
        +MovingToStation = 
        +ArrivedAtStation = 
        +BusyAtStation = 
        +DoneAtStation = 
    }
```

## Values

| Name | Value |
| ---- | ----- |
| `NoStationOrDestination` | `0` |
| `MovingToStation` | `` |
| `ArrivedAtStation` | `` |
| `BusyAtStation` | `` |
| `DoneAtStation` | `` |

## Declaration

```st
{attribute &#39;qualified_only&#39;}
{attribute &#39;strict&#39;}
TYPE E_CM_XTS_Mover_Status :
(
	NoStationOrDestination := 0,
	MovingToStation, 
	ArrivedAtStation, 
	BusyAtStation, 
	DoneAtStation
);
END_TYPE
```

