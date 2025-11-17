
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [Data Types](all-Data-Types) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_AnalogPositionFeedback/_DUTs/ST_CM_MotorDol_AF_Config.TcDUT](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motor/CM_MotorDol/CM_MotorDol_AnalogPositionFeedback/_DUTs/ST_CM_MotorDol_AF_Config.TcDUT)

# ST_CM_MotorDol_AF_Config (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_CM_MotorDol_AF_Config {
        ST_CM_MotorDol_Config stCmMotorDol
        ST_AnalogInput_Config stFbPosition
        ST_AlarmHandler_Config stAlmNotInPosition
        ST_AlarmHandler_Config stAlmFeedbackPosition
        ST_AlarmHandler_Config stAlmSoftLimitFwd
        ST_AlarmHandler_Config stAlmSoftLimitRev
        LREAL fPositionOffset
        LREAL fPositionLimitMax
        LREAL fPositionLimitMin
        LREAL fStopDistance_Fwd
        LREAL fStopDistance_Rev
        LREAL fInPositionWindow
        LREAL fFeedbackPositionDeviation
        TIME tmMaxTimeRampDown
        TIME tmMaxTimePositioning
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_CM_MotorDol_AF_Config structClass
```

## Members

| Name | Type | Init | 			Description			 |
| ---- | ---- | ---- | ----------- |
| `stCmMotorDol` |`ST_CM_MotorDol_Config`| `` | Base CM's |
| `stFbPosition` |`ST_AnalogInput_Config`| `` | Digital inputs. n.a.. Analog inputs; Analog Input feedback position |
| `stAlmNotInPosition` |`ST_AlarmHandler_Config`| `(nIDnr := 10, stEventEntry := TC_EVENTS.ec_GSBF_ControlModules.CM_MotorDol_AF_AlmNotInPosition)` | Digital outputs. n.a.. Alarms; Alarm not in position |
| `stAlmFeedbackPosition` |`ST_AlarmHandler_Config`| `(nIDnr := 11, stEventEntry := TC_EVENTS.ec_GSBF_ControlModules.CM_MotorDol_AF_AlmFeedbackPosition)` | Alarm feedback position |
| `stAlmSoftLimitFwd` |`ST_AlarmHandler_Config`| `(nIDnr := 12, stEventEntry := TC_EVENTS.ec_GSBF_ControlModules.CM_MotorDol_AF_AlmSoftLimitFwd)` | Alarm actual position is above the limit max |
| `stAlmSoftLimitRev` |`ST_AlarmHandler_Config`| `(nIDnr := 13, stEventEntry := TC_EVENTS.ec_GSBF_ControlModules.CM_MotorDol_AF_AlmSoftLimitRev)` | Alarm actual position is below the limit min |
| `fPositionOffset` |`LREAL`| `0.0` | Others; Offset at the hardware position |
| `fPositionLimitMax` |`LREAL`| `999999.0` | Soft limit maximum / forward direction |
| `fPositionLimitMin` |`LREAL`| `-999999.0` | Soft limit minimum / reverse direction |
| `fStopDistance_Fwd` |`LREAL`| `1.0` | Positioning stop hysteresis |
| `fStopDistance_Rev` |`LREAL`| `1.0` | Positioning stop hysteresis |
| `tmMaxTimeRampDown` |`TIME`| `T#5S` | Maximum time from stop command to standing still |
| `fInPositionWindow` |`LREAL`| `1.0` | In position Window |
| `tmMaxTimePositioning` |`TIME`| `T#10S` | Maximum time for positioning movement |
| `fFeedbackPositionDeviation` |`LREAL`| `0.1` | Minimal distance the motor is allowed to run in 100ms |

## Declaration

```st
(* Struct for CM_MotorDol_AF configurations *)
TYPE ST_CM_MotorDol_AF_Config :
STRUCT
	// Base CM's
	stCmMotorDol					: ST_CM_MotorDol_Config;
	
	// Digital inputs
	// n.a. 
	
	// Analog inputs
	stFbPosition					: ST_AnalogInput_Config;	// Analog Input feedback position
	
	// Digital outputs
	// n.a. 
	
	// Alarms
	stAlmNotInPosition				: ST_AlarmHandler_Config := (nIDnr := 10, stEventEntry := TC_EVENTS.ec_GSBF_ControlModules.CM_MotorDol_AF_AlmNotInPosition);		// Alarm not in position
	stAlmFeedbackPosition			: ST_AlarmHandler_Config := (nIDnr := 11, stEventEntry := TC_EVENTS.ec_GSBF_ControlModules.CM_MotorDol_AF_AlmFeedbackPosition);		// Alarm feedback position
	stAlmSoftLimitFwd				: ST_AlarmHandler_Config := (nIDnr := 12, stEventEntry := TC_EVENTS.ec_GSBF_ControlModules.CM_MotorDol_AF_AlmSoftLimitFwd);		// Alarm actual position is above the limit max
	stAlmSoftLimitRev				: ST_AlarmHandler_Config := (nIDnr := 13, stEventEntry := TC_EVENTS.ec_GSBF_ControlModules.CM_MotorDol_AF_AlmSoftLimitRev);		// Alarm actual position is below the limit min
	
	// Others
	fPositionOffset					: LREAL := 0.0;			// Offset at the hardware position
	fPositionLimitMax				: LREAL := 999999.0;	// Soft limit maximum / forward direction
	fPositionLimitMin				: LREAL := -999999.0;	// Soft limit minimum / reverse direction
	fStopDistance_Fwd				: LREAL := 1.0;			// Positioning stop hysteresis
	fStopDistance_Rev				: LREAL := 1.0;			// Positioning stop hysteresis
	tmMaxTimeRampDown				: TIME	:= T#5S;		// Maximum time from stop command to standing still
	fInPositionWindow				: LREAL := 1.0;			// In position Window
	tmMaxTimePositioning			: TIME 	:= T#10S;		// Maximum time for positioning movement
	fFeedbackPositionDeviation		: LREAL := 0.1;			// Minimal distance the motor is allowed to run in 100ms
END_STRUCT
END_TYPE
```

