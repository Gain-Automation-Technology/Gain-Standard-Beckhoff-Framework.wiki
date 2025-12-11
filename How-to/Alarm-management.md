# Introduction
The alarm system of the library is based on the Event logger of TwinCAT. The alarm system is based on 2 major functions:
- FB_Alarmhander
- FB_AlarmCollector

The Alarm handler is used to create an alarm or message. For each alarm in the program a instance of the Alarm handler is necessary. Multiple alarms can be collected with an alarm collector to collect the state of multiple alarms. Normally every module (unit, equipment or control) has an alarm collector to collect the alarm state of a module.

# Working principle

## Alarm handler

For each alarm an alarm handler has to be created. An example is given below:

### Declaration:
```pascal
s_fbAlmThermal		 				: FB_AlarmHandler;
```

### Initialization in method _m_Init:
```pascal
s_fbAlmThermal.p_bCfgAutoReset      := FALSE;
s_fbAlmThermal.p_bCfgEnable	        := TRUE;
s_fbAlmThermal.p_eCfgSeverity	    := E_Alarm_Severity.Error;
s_fbAlmThermal.p_tmCfgDelay	        := T#1S;
s_fbAlmThermal.p_stCfgEventEntry    := TC_EVENTS.GSBF_TcAlarm_CM_MotorDol.AlmThermal;
s_fbAlmThermal.p_itfAlarmCollector  := s_fbAlarmCollector;
```

In the configuration the settings of the alarm can been set. The following settings are available:

| Property | Description |
| -------- | ----------- |
| p_bCfgAutoReset | Determine of an alarm is automatically reset when the alarm condition is gone |
| p_bCfgEnable | Alarm is enabled. This option can be used to disable a alarm when it is not used |
| p_eCfgSeverity | Severity level of the alarm (see E_Alarm_Severity) |
| p_tmCfgDelay | Delay before alarm is triggered |
| p_stCfgEventEntry | Event Entry of the Twincat event logger configured in the Event Classes of Twincat |
| p_itfAlarmCollector | Connection to the alarm collector |


### The alarm condition is handled in method _m_Alarms:
```pascal
(* Thermal motor error *)
s_fbAlmThermal.m_Update(
	i_bCmdRaise	:= NOT s_fbHardware.p_itfThThermOk.p_bStaValue
					AND p_bStaEnable,
	i_sMessage := ''
);
```
| Input | Description |
| -------- | ----------- |
| i_bCmdRaise | Alarm condition to raise an alarm. When a Delay time is configured raising is delayed. When the alarm condition is shorter than the delay time, the alarm is not raised. |
| i_sMessage | Extra message added as an argument to the event text. This can been used to add an error id to a message on the screen. |

# Alarm levels
The level severity level of each alarm handler can be configured. The standard levels are available in the enumerator E_Alarm_Severity. These are:

```Pascal
TYPE E_Alarm_Severity :
	(
		None			:= 0,
		Verbose			:= Param_Alarms.c_nVerboseStart,
		Info			:= Param_Alarms.c_nInfoStart,
		Warning			:= Param_Alarms.c_nWarningStart,
		Error			:= Param_Alarms.c_nErrorStart,
		Critical		:= Param_Alarms.c_nCriticalStart
	)
UINT;
END_TYPE
```

Each alarm level can have 10 sublevels (0 .. 9) these sublevels can be declared as follow:
```pascal
s_fbAlmThermal.p_eCfgSeverity	    := E_Alarm_Severity.Error + 1;
```

Sublevels are useful for converting alarm action to machine actions. For example:
- **Warning** gives **Held** as action
- **Warning + 1** gives **Suspend** as action

## Alarm collector

The alarm collector, collects the status of multiple alarms and other collectors to an alarm status. As result the collector gives the highest active alarm level from all handles behind the collector or other child collectors. This result can be used in the mode management of the machine or installation to do some actions. For example to do a stop when there is an alarm with severity level _Error_ active. Normally every module, unit, equipment or control, has it's one collector. The equipment modules collector, collect the status of all the control module collectors and alarm handlers used in the equipment. The unit collector, collects the status of all equipment module collector and alarm handlers in the unit. See the figure below for an example:
```mermaid
flowchart LR

    subgraph em1
    subgraph s_cmMotor1
        A1[s_fbAlmThermal<br>FB_AlarmHandler] --> C1[s_fbCollector<br>FB_AlarmCollector]
        A2[s_fbAlmTimeOut<br>FB_Alarmhandler] --> C1
    end

    subgraph s_cmMotor2
        A3[s_fbAlmThermal<br>FB_AlarmHandler] --> C2[s_fbCollector<br>FB_AlarmCollector]
        A4[s_fbAlmTimeOut<br>FB_Alarmhandler] --> C2
    end

    C1 --> C3[s_fbCollector<br>FB_AlarmCollector]
    C2 --> C3
    A5[s_fbAlmNoProduct<br>FB_AlarmHandler] --> C3
    A6[s_fbAlmWrongPos<br>FB_AlarmHandler] --> C3
    end

    C3 --> C4[s_fbCollector<br>FB_AlarmCollector]
    C4 --> MM["Mode Management"]
```


# Using the alarm handler
# Using the alarm collector
