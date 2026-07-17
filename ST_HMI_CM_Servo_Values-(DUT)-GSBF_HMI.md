
<div style="margin-bottom: 12px;">
	<a href="GSBF_HMI-library" style="text-decoration:none;">⬅️ Back to GSBF_HMI Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GSBF_HMI](GSBF_HMI-library)

Source: [GSBF_HMI/POUs/4_Control_Modules/HMI_CM_Servo/DUT/ST_HMI_CM_Servo_Values.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_HMI/blob/main/GSBF_HMI/POUs/4_Control_Modules/HMI_CM_Servo/DUT/ST_HMI_CM_Servo_Values.TcDUT)

# ST_HMI_CM_Servo_Values (STRUCT)

## Class Diagram

```mermaid
classDiagram
    class ST_HMI_CM_Servo_Values {
        LREAL fActualPos
        LREAL fActualSpeed
        LREAL fActualFollowingError
        LREAL fActualTorque
        LREAL fMinPos
        LREAL fMaxPos
        BOOL bIsEnabled
        BOOL bIsMinPosLimited
        BOOL bIsMaxPosLimited
        BOOL bIsMoving
        BOOL bHasErrorActive
        BOOL bIsReferenced
        BOOL bIsPositioned
        BOOL bHasBrake
        DINT nErrorCode
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_HMI_CM_Servo_Values:::structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `fActualPos` |`LREAL`| `` | Values to HMI; Actual servo position |
| `fActualSpeed` |`LREAL`| `` | Actual servo speed |
| `fActualFollowingError` |`LREAL`| `` | Actual servo following error |
| `fActualTorque` |`LREAL`| `` | Actual servo torque |
| `fMinPos` |`LREAL`| `` |  |
| `fMaxPos` |`LREAL`| `` |  |
| `bIsEnabled` |`BOOL`| `` |  |
| `bIsMinPosLimited` |`BOOL`| `` |  |
| `bIsMaxPosLimited` |`BOOL`| `` |  |
| `bIsMoving` |`BOOL`| `` |  |
| `bHasErrorActive` |`BOOL`| `` |  |
| `bIsReferenced` |`BOOL`| `` |  |
| `bIsPositioned` |`BOOL`| `` | Actual position is near/on the target position. |
| `nErrorCode` |`DINT`| `` |  |
| `bHasBrake` |`BOOL`| `` |  |

