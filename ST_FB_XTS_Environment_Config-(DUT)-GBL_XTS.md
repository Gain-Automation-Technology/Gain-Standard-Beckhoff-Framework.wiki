
<div style="margin-bottom: 12px;">
	<a href="GBL_XTS-library" style="text-decoration:none;">⬅️ Back to GBL_XTS Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Environment/DUTs/ST_FB_XTS_Environment_Config.TcDUT](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/5_Auxiliary/XTS/XTS_Environment/DUTs/ST_FB_XTS_Environment_Config.TcDUT)

# ST_FB_XTS_Environment_Config (ENUM)

## Structure

```mermaid
classDiagram
    class ST_FB_XTS_Environment_Config {
        &lt;&lt;enumeration&gt;&gt;
        stAlarmCollector
        stAlmMoverDetectionFailed = (nIDnr := 1, stEventEntry := TC_EVENTS.ec_GBL_XTS_Alarms.FB_XTS_Environment_AlmMoverDetectionFailed)
        stAlmNotAllMoverPositionsValid = (nIDnr := 2, stEventEntry := TC_EVENTS.ec_GBL_XTS_Alarms.FB_XTS_Environment_AlmNotAllMoverPositionsValid)
        stAlmExpectedAndDetectedMoversNotEqual = (nIDnr := 3, stEventEntry := TC_EVENTS.ec_GBL_XTS_Alarms.FB_XTS_Environment_AlmExpectedAndDetectedMoversNotEqual)
        stAlmDCLinkVoltageNotOk = (nIDnr := 4, stEventEntry := TC_EVENTS.ec_GBL_XTS_Alarms.FB_XTS_Environment_AlmDCLinkVoltageNotOk)
        stAlmDriveStatus = (nIDnr := 5, stEventEntry := TC_EVENTS.ec_GBL_XTS_Alarms.FB_XTS_Environment_AlmDriveStatus)
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class ST_FB_XTS_Environment_Config enumClass
```

## Members

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `stAlarmCollector` |`ST_AlarmCollector_Config`| `` | Alarms |
| `stAlmMoverDetectionFailed` |`ST_AlarmHandler_Config`| `(nIDnr := 1, stEventEntry := TC_EVENTS.ec_GBL_XTS_Alarms.FB_XTS_Environment_AlmMoverDetectionFailed)` |  |
| `stAlmNotAllMoverPositionsValid` |`ST_AlarmHandler_Config`| `(nIDnr := 2, stEventEntry := TC_EVENTS.ec_GBL_XTS_Alarms.FB_XTS_Environment_AlmNotAllMoverPositionsValid)` |  |
| `stAlmExpectedAndDetectedMoversNotEqual` |`ST_AlarmHandler_Config`| `(nIDnr := 3, stEventEntry := TC_EVENTS.ec_GBL_XTS_Alarms.FB_XTS_Environment_AlmExpectedAndDetectedMoversNotEqual)` |  |
| `stAlmDCLinkVoltageNotOk` |`ST_AlarmHandler_Config`| `(nIDnr := 4, stEventEntry := TC_EVENTS.ec_GBL_XTS_Alarms.FB_XTS_Environment_AlmDCLinkVoltageNotOk)` |  |
| `stAlmDriveStatus` |`ST_AlarmHandler_Config`| `(nIDnr := 5, stEventEntry := TC_EVENTS.ec_GBL_XTS_Alarms.FB_XTS_Environment_AlmDriveStatus)` |  |

## Declaration

```st
(*
Contains digital input config for reference, AlarmHandler configurations, etc.*)
TYPE ST_FB_XTS_Environment_Config EXTENDS ST_CM_Base_Config :
STRUCT
	// Alarms 
	stAlarmCollector			: ST_AlarmCollector_Config; // Configuration of the AlarmCollector

	stAlmMoverDetectionFailed				: ST_AlarmHandler_Config := (nIDnr := 1, stEventEntry := TC_EVENTS.ec_GBL_XTS_Alarms.FB_XTS_Environment_AlmMoverDetectionFailed);		
	stAlmNotAllMoverPositionsValid	 		: ST_AlarmHandler_Config := (nIDnr := 2, stEventEntry := TC_EVENTS.ec_GBL_XTS_Alarms.FB_XTS_Environment_AlmNotAllMoverPositionsValid);				
	stAlmExpectedAndDetectedMoversNotEqual	: ST_AlarmHandler_Config := (nIDnr := 3, stEventEntry := TC_EVENTS.ec_GBL_XTS_Alarms.FB_XTS_Environment_AlmExpectedAndDetectedMoversNotEqual);		
	stAlmDCLinkVoltageNotOk					: ST_AlarmHandler_Config := (nIDnr := 4, stEventEntry := TC_EVENTS.ec_GBL_XTS_Alarms.FB_XTS_Environment_AlmDCLinkVoltageNotOk);	 	
	stAlmDriveStatus						: ST_AlarmHandler_Config := (nIDnr := 5, stEventEntry := TC_EVENTS.ec_GBL_XTS_Alarms.FB_XTS_Environment_AlmDriveStatus);	 	
	
END_STRUCT
END_TYPE
```

