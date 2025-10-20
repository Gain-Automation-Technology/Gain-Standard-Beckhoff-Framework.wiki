
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL_HMI Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/4_Control_Modules/HMI_CM_Servo/DUT/E_HMI_CM_Servo_MoveAbsMode_Direction.TcDUT](https://github.com/Gain-Automation-Technology/GBL_HMI/blob/main/GBL_HMI/POUs/4_Control_Modules/HMI_CM_Servo/DUT/E_HMI_CM_Servo_MoveAbsMode_Direction.TcDUT)

# E_HMI_CM_Servo_MoveAbsMode_Direction (ALIAS)

## Enumeration

```mermaid
classDiagram
    class E_HMI_CM_Servo_MoveAbsMode_Direction {
        +MoveToAbsPosition = 
    }
```

## Values

| Name | Value |
| ---- | ----- |
| `MoveToAbsPosition` | `` |

## Declaration

```st
{attribute &#39;qualified_only&#39;}
{attribute &#39;strict&#39;}
TYPE E_HMI_CM_Servo_MoveAbsMode_Direction :
(
	MoveToAbsPosition,				// Move to an absolute position
	MoveToModuloPosShortestWay,		// Move to a modulo position with the shortest way (forward or reverse)
	MoveToModuloPosAllwaysPositive,	// Move to a modulo position allways forwards
	MoveToModuloPosAllwaysNegative	// Move to a modulo position always reverse
);
END_TYPE
```

