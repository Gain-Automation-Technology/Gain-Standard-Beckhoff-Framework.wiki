<div style="margin-bottom: 12px;">
  <a href="How-to" style="text-decoration:none;">⬅️ Back to How-to Guides</a>
</div>
<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 8px; margin-bottom: 24px; color: white;">
  <h1 style="margin: 0; color: white; font-size: 28px;">📚 alarm management</h1>
  <p style="margin: 8px 0 0 0; opacity: 0.9; font-size: 16px;">Gain Standard Beckhoff Framework - How-to Guide</p>
</div>

<div style="background: #f8f9fa; border-left: 4px solid #28a745; padding: 16px; margin-bottom: 24px;">
  <strong>💡 Quick Navigation</strong><br>
  Use your browser's table of contents (Ctrl+F to search) or the section headers below to quickly jump to specific parts of this guide.
</div>

<div style="max-width: 900px; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; line-height: 1.6;">

<div style="margin-bottom: 12px;">
  <a href="How-to" style="text-decoration:none;">⬅️ Back to How-to Guides</a>
</div>
<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 8px; margin-bottom: 24px; color: white;">
  <h1 style="margin: 0; color: white; font-size: 28px;">📚 Alarm management</h1>
  <p style="margin: 8px 0 0 0; opacity: 0.9; font-size: 16px;">Gain Standard Beckhoff Framework - How-to Guide</p>
</div>

<div style="background: #f8f9fa; border-left: 4px solid #28a745; padding: 16px; margin-bottom: 24px;">
  <strong>💡 Quick Navigation</strong><br>
  Use your browser's table of contents (Ctrl+F to search) or the section headers below to quickly jump to specific parts of this guide.
</div>

<div style="max-width: 900px; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; line-height: 1.6;">

___
## Table Of Contents

- [Introduction](#introduction)
- [Working principle](#working-principle)
  - [Alarm handler](#alarm-handler)
    - [Declaration](#declaration)
    - [Initialization](#initialization)
    - [The alarm condition](#the-alarm-condition)
    - [Alarm levels](#alarm-levels)
  - [Alarm collector](#alarm-collector)
    - [Alarm diagram](#alarm-diagram)
    - [Alarm collector usage](#alarm-collector-usage)
- [Alarm text](#alarm-text)

# Introduction
The alarm system of the library is based on the Event logger of TwinCAT. The alarm system is based on 2 major functions:
- FB_Alarmhander
- FB_AlarmCollector

The Alarm handler is used to create an alarm or message. For each alarm in the program a instance of the Alarm handler is necessary. Multiple alarms can be collected with an alarm collector to collect the state of multiple alarms. Normally every module (unit, equipment or control) has an alarm collector to collect the alarm state of a module.

# Working principle

## Alarm handler
For each alarm an alarm handler has to be created. An example is given below:

### Declaration
```pascal
s_fbAlmThermal		 				: FB_AlarmHandler;
```

### Initialization 
The initialization is normally handled in in method _m_Init.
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

### The alarm condition
The alarm condition is normally is handled in method _m_Alarms.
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

Another way to raise an alarm is to use the method m_CmdRaise. This method can be called inside a sequencer for example. In _m_alarms the m_update method has to be called without arguments to update the alarm handler.

### Alarm levels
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

The alarm collector, collects the status of multiple alarms and other collectors to an alarm status. As result the collector gives the highest active alarm level from all handles behind the collector or other child collectors. This result can be used in the mode management of the machine or installation to do some actions. For example to do a stop when there is an alarm with severity level _Error_ active. Normally every module, unit, equipment or control, has it's one collector. The equipment modules collector, collect the status of all the control module collectors and alarm handlers used in the equipment. The unit collector, collects the status of all equipment module collector and alarm handlers in the unit. 

### Alarm diagram
```mermaid
flowchart LR

    subgraph EM1["em1"]
        subgraph CM1["s_cmMotor1"]
            A1["s_fbAlmThermal<br/>FB_AlarmHandler"] --> C1
            A2["s_fbAlmTimeOut<br/>FB_AlarmHandler"] --> C1
            C1["s_fbCollector<br/>FB_AlarmCollector"]
        end

        subgraph CM2["s_cmMotor2"]
            A3["s_fbAlmThermal<br/>FB_AlarmHandler"] --> C2
            A4["s_fbAlmTimeOut<br/>FB_AlarmHandler"] --> C2
            C2["s_fbCollector<br/>FB_AlarmCollector"]
        end

        C1 --> C3
        C2 --> C3

        A5["s_fbAlmNoProduct<br/>FB_AlarmHandler"] --> C3
        A6["s_fbAlmWrongPos<br/>FB_AlarmHandler"] --> C3

        C3["s_fbCollector<br/>FB_AlarmCollector"]
    end

    C3 --> C4["s_fbCollector<br/>FB_AlarmCollector"]
    C4 --> MM["Mode Management"]
```

### Alarm collector usage
```pascal
s_fbAlarmCollector(
    i_bReqEnable	                    := p_bStaEnable, 
    i_bReqReset		                    := i_bReqReset,
    i_itfAlarmCollector_Parent		    := i_itfAlarmCollector_Parent);
s_fbAlarmCollector.p_stCfgEventEntry    := s_itfConfig_CmBase.p_stCfgEventEntry;
```

| Input | Description |
| -------- | ----------- |
| i_bReqEnable | Enable the alarm collector |
| i_bReqReset | reset all alarms and child collectors connected to ths collector. Reset is done in one direction. The collectors above are not reset. |
| i_itfAlarmCollector_Parent | when available the parent alarm collector |

The property p_stCfgEventEntry can be filled with a Twincat EventEntry this can be used to add some extra text to the alarm text. This option is described below [Alarm text](#alarm-text)

There also some outputs available:
| Output | Description |
| -------- | ----------- |
| q_bReqReset | Reset pulse of 1 second. |
| q_bOsrReset | Reset pulse rising edge. |
| q_bOsfReset | Reset puls falling edge. |

The reset outputs can be used to reset, for example hardware devices. The reset hardware devices on a proper way, the hardware has to be reset on the rising edge of the alarm pulse. Internal the message is cleared on the falling edge. The effect is that the hardware is reset before the message is reset. This avoid the need of a double reset click.

The are some useful methods and properties that can be used. These are:

- m_GetActiveAlarms. This method kan be used to count the number of alarms with a certain state range. The minimum and maximum severity can been given as input parameter. The result of this method is the number of active alarms within this range.
- p_bStaRaised. This property is TRUE when there is one or more alarms with a severity higher than _None_
- p_eAlarmState. This property gives the highest state of al active alarms.
# Alarm text
To show the correct alarm text on a hmi the Event logger of TwinCat is used as base for the alarm handling. Every alarm can be configured with it's one EventEntry. Event entries can be made in TwinCat. When an alarm is raised some extra information is added to the alarm as an extra Arguments. These arguments can be showed in the alarm message.

To show these arguments in the alarm text a marking with the notation {n} is used. 

Example:

Configured text
```
    {7}{6}{5}{4}{3}{2} - Servo drive error. Code: {1}
```
Showed text:
```
    Divider A - M101 - Servo drive error. Code: 417404
```
Explanation of the fields:

| Field | Explanation |
|--|--|
| {0} | Instance path of the alarm handler |
| {1} | i_sMessage |
| {2} | 1st separation character configured in Param_Alarms.c_saCharBetweenEventEntryArguments |
| {3} | Event entry text of the alarm collector (p_stCfgEventEntry) |
| {4} | 2nd separation character configured in Param_Alarms.c_saCharBetweenEventEntryArguments |
| {5} | Event entry text of the parent of the alarm collector (p_stCfgEventEntry) |
| {6} | 3nd separation character configured in Param_Alarms.c_saCharBetweenEventEntryArguments |
| {7} | Event entry text of the grandparent of the alarm collector (p_stCfgEventEntry) |
| {8} | 4nd separation character configured in Param_Alarms.c_saCharBetweenEventEntryArguments |
| {9} | Event entry text of the great-grandparent of the alarm collector (p_stCfgEventEntry) |
| ... | ... |
| {20} | 10nd separation character configured in Param_Alarms.c_saCharBetweenEventEntryArguments |
| {21} | Event entry text of the great-...-great-grandparent of the alarm collector (p_stCfgEventEntry) |

When there isn't an alarm collector the arguments is filled with an empty strings ('')

**Important**

Set HideNeedlessArguments to 1 in Datatypes in the TMC editor

<img width="800" height="280" alt="image" src="https://github.com/user-attachments/assets/11c92765-3da6-4985-8c3a-51442a5b7fee" />

</div>

---


</div>
---
---