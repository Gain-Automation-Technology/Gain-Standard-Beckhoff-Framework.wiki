
<div style="margin-bottom: 12px;">
	<a href="GBL_XTS-library" style="text-decoration:none;">⬅️ Back to GBL_XTS Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL_XTS](GBL_XTS-library)

Source: [GBL_XTS/POUs/4_Control_Modules/CM_MotionGroup_Base/_DUTs/ST_CM_MotionGroup_Base_Config.TcDUT](https://github.com/Gain-Automation-Technology/GBL_XTS/blob/main/GBL_XTS/POUs/4_Control_Modules/CM_MotionGroup_Base/_DUTs/ST_CM_MotionGroup_Base_Config.TcDUT)

# ST_CM_MotionGroup_Base_Config (STRUCT)

## Structure

```mermaid
classDiagram
    class ST_CM_MotionGroup_Base_Config {
        ST_AlarmCollector_Config stAlarmCollector
        ST_AlarmHandler_Config stAlmGroupError
        ST_AlarmHandler_Config stAlmGroupCommand
    }

    %% Styling
    classDef structClass fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    class ST_CM_MotionGroup_Base_Config structClass
```

## Members

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `stAlarmCollector` |`ST_AlarmCollector_Config`| `` | / Configuration of the AlarmCollector |
| `stAlmGroupError` |`ST_AlarmHandler_Config`| `(nIDnr := 1, stEventEntry := TC_EVENTS.ec_GBL_XTS_Alarms.CM_MotionGroup_AlmGroupError)` |  |
| `stAlmGroupCommand` |`ST_AlarmHandler_Config`| `(nIDnr := 2, stEventEntry := TC_EVENTS.ec_GBL_XTS_Alarms.CM_MotionGroup_AlmGroupError)` |  |

## Declaration

```st
/// Struct for  motion group 
TYPE ST_CM_MotionGroup_Base_Config :
STRUCT
	/// Configuration of the AlarmCollector
	stAlarmCollector	: ST_AlarmCollector_Config;
	stAlmGroupError		: ST_AlarmHandler_Config := (nIDnr := 1, stEventEntry := TC_EVENTS.ec_GBL_XTS_Alarms.CM_MotionGroup_AlmGroupError);
	stAlmGroupCommand	: ST_AlarmHandler_Config := (nIDnr := 2, stEventEntry := TC_EVENTS.ec_GBL_XTS_Alarms.CM_MotionGroup_AlmGroupError);
END_STRUCT
END_TYPE
```

