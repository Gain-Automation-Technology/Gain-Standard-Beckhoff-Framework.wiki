<div style="margin-bottom: 12px;">
  <a href="How-to" style="text-decoration:none;">⬅️ Back to How-to Guides</a>
</div>
<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 8px; margin-bottom: 24px; color: white;">
  <h1 style="margin: 0; color: white; font-size: 28px;">📚 use the logger</h1>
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
- [Using the logger](#using-the-logger)
- [Adding addons](#adding-addons)
	- [File logger](#file-logger)
		- [Example](#example)
	- [Output logger](#output-logger)
		- [Example](#example-1)
	- [Event logger](#event-logger)
		- [Example](#example-2)
- [Severity](#severity)
	- [Example](#example-3)
	- [](#)
___
# Introduction
For debugging and logging the functions in the library uses a default logger. Not only exceptions are logged but also start, stopping of motors, sending servo commands etc. The logger has various severity levels. The levels are:

```pascal
TYPE E_LogSeverity :
(
	None	:= 0,
	Fatal	:= 1,
	Error	:= 2,
	Warn	:= 3,
	Info	:= 4,
	Debug	:= 5,
	Trace	:= 6
);
END_TYPE
```
It's possible to route the logger information to files, Twincat output window or the Event logger. Each output can have a different maximal severity level. For example: levels _Error_ and _Fatal_ can be logged to a file and all levels can be logged to the Twincat output window.

## Working principle
The logger exists of a logger core function block _FB_LoggerCore_ this FB is used to send logdata to a an addon who handles the output of the logger. It's possible to add multiple addons to the core logger.

```mermaid
flowchart TD
    A[Program] -->|Message to log| B[g_fbLogger<br>_FB_LoggerCore_]
    B --> C[File logger<br>_FB_LoggerToFile_]
    B --> D[Output logger<br>_FB_LoggerToOutput_]
```

# Using the logger
The logger has an internal string builder to build a message to send. To send some log information to the logger can be done:
```pascal
//First initialize the logger with some information of the calling object and the message to log
g_fbLogger.m_InitLog(
			i_sPosition 	:= __POSITION(),
			i_sPouName	:= __POUNAME(),
			i_sInstance 	:= p_sInstancePath, 
			i_sDescription 	:= 'This is a message');

//Add optional parameter to log. Only when necessary
g_fbLogger.m_AddStringParam('PrevName',s_sPrevLogStep); 
g_fbLogger.m_AddIntParam('PrevNr',s_nPrevLogStep); 
g_fbLogger.m_AddStringParam('ActName',s_sActLogStep); 
g_fbLogger.m_AddIntParam('ActNr',s_nActLogStep); 
g_fbLogger.m_AddStringParam('PrevStepTime[s]',TIME_TO_STRING(s_tmPrevLogStepTime));

//Finish string builder and write information to the output logger
g_fbLogger.m_Finish(i_eSeverity := E_LogSeverity.Debug);

```

It's also possible to use the logger without the string builder:
```pascal
g_fbLogger.m_Direct(
			i_sPosition 	:= __POSITION(),
			i_sPouName	:= __POUNAME(),
			i_sInstance 	:= p_sInstancePath,
			i_eSeverity := E_LogSeverity.Debug,
			i_sDescription 	:= 'This is a message');

```
__POSITION and __POUNAME are new Twincat version 4026 functions. In a 4024 version type a string value.

<font size=5>⚠️</font>Do not write log information every plc cycle. This will overload the Beckhoff system. It's possible to write multiple message in 1 plc scan, but not to many. 

<font size=5>⚠️</font> Make sure to also write the severity of the main logger instance:
```pascal
g_fbLogger.p_eSeverityLevel := E_LogSeverity.Trace; 'E.g level' 
```

# Adding addons
When the library is used with the default settings, there is no output logger added as addon. With the method _m_AddLogger_ output loggers can be added.

```pascal
VAR
	s_fbOutput_Logger	: FB_LoggerToOutput;
END_VAR

//Call cyclic In the main program
//Only g_fbLogger has to been called
//g_fbLogger call internally the addons
g_fbLogger.m_AddLogger(s_fbOutput_Logger);
g_fbLogger();
```
## File logger
The file logger write the logging to a file. It's possible to create every day, week or month a new file. Old files are automatically removed after xx days.
### Example
Code:
```pascal
VAR
	s_fbFile_Logger		: FB_LoggerToFile;
END_VAR

s_fbFile_Logger.p_bCfgAddColumn_Instance := TRUE;
s_fbFile_Logger.p_bCfgAddColumn_Position := TRUE;
s_fbFile_Logger.p_bCfgAddColumn_PouName := TRUE;
s_fbFile_Logger.p_eCfgFileInterval := E_LogToFile_FileInterval.Day;
s_fbFile_Logger.p_eSeverityLevel := E_LogSeverity.Debug;
s_fbFile_Logger.p_nCfgFileLifeTime := 5; // in day's
s_fbFile_Logger.p_nCfgMaxBufferFlushIntervalMs := 1000; // Internal text buffer is flushed after xx msec
s_fbFile_Logger.p_sCfgDirectory := 'C:\log\';
s_fbFile_Logger.p_sCfgFileExtension := 'csv';
s_fbFile_Logger.p_sCfgFileName := 'Logging'; // Name is automatically extend with creation date
s_fbFile_Logger.p_sCfgSeparationChars := ';';// Separation between parameters

g_fbLogger.m_AddLogger(s_fbFile_Logger);
```

Example of the file logger output:
```
2025-10-22T15:05:51.175066600Z;Debug;Line 7, Column 2 (Impl);CM_MotorDol_Base.m_StartFwd;P_Test_MotorDOL.s_cmMotorDol;
2025-10-22T15:05:51.175055600Z;Debug;Line 7, Column 2 (Impl);CM_MotorDol_Base.m_StartFwd;P_Test_MotorDOL.s_cmMotorDol;
2025-10-22T15:05:58.575049200Z;Debug;Line 7, Column 2 (Impl);CM_MotorDol_Base.m_StartRev;P_Test_MotorDOL.s_cmMotorDol;
2025-10-22T15:05:58.575055700Z;Debug;Line 7, Column 2 (Impl);CM_MotorDol_Base.m_StartRev;P_Test_MotorDOL.s_cmMotorDol;
2025-10-22T15:06:02.565056400Z;Debug;Line 6, Column 2 (Impl);CM_MotorDol_Base.m_Stop;P_Test_MotorDOL.s_cmMotorDol;
2025-10-22T15:06:02.565063200Z;Debug;Line 6, Column 2 (Impl);CM_MotorDol_Base.m_Stop;P_Test_MotorDOL.s_cmMotorDol;
```
## Output logger
The output logger write log information to the Error list window of Twincat.
### Example
Code:
```pascal
VAR
	s_fbOutput_Logger	: FB_LoggerToOutput;
END_VAR

s_fbOutput_Logger.p_eSeverityLevel := E_LogSeverity.Debug;
s_fbOutput_Logger.p_sCfgSeparationChars := ';';

g_fbLogger.m_AddLogger(s_fbOutput_Logger);
```
Result:
<img src="https://github.com/user-attachments/assets/87450f90-de3b-4301-890d-403c8a489d40" />

## Event logger
The event logger write log information to the Twincat event logger.
### Example
Code:
```pascal
VAR
	s_fbTcEvent_Logger	: FB_LoggerToTcEvent;
END_VAR

s_fbTcEvent_Logger.p_eSeverityLevel := E_LogSeverity.Debug;
s_fbTcEvent_Logger.p_sCfgSeparationChars := ',';

g_fbLogger.m_AddLogger(s_fbTcEvent_Logger);
```
Result:
<img src="https://github.com/user-attachments/assets/b527dfe4-80ed-44d4-813a-1ef9ca5223b9" />

# Severity
The maximum severity can be set for each logger and the core logger. To include/exclude certain elements to the active log the severity can be changed within the program cycle. ('None' highest severity, 'Trace' lowest severity). Before something is logged it must comply to both severity, must be higher than main logger severity and higher than the add-on severity.

## Example
Code:
```pascal
//Set the most used severity for the loggers
s_fbOutput_Logger.p_eSeverityLevel := E_LogSeverity.Debug;
s_fbFile_Logger.p_eSeverityLevel := E_LogSeverity.Error;

g_fbLogger.p_eSeverityLevel := E_LogSeverity.Trace;

//Direct log, writes to the output logger, but not the file logger
g_fbLogger.m_Direct(i_eSeverity := E_LogSeverity.Debug)

//Direct log, writes to both the output and file logger
g_fbLogger.m_Direct(i_eSeverity := E_LogSeverity.Error)

/////////////////////////////////////
//Change global severity level
/////////////////////////////////////
g_fbLogger.p_eSeverityLevel := E_LogSeverity.Error;

//Same direct log functions but this time the output is different due to change of main logger severity above
//Direct log, does not write to any logger as main logger has a lower severity
g_fbLogger.m_Direct(i_eSeverity := E_LogSeverity.Debug)

//Direct log, writes to both the output and file logger
g_fbLogger.m_Direct(i_eSeverity := E_LogSeverity.Error)

/////////////////////////////////////
//Change global severity level back to Trace within same cycle
/////////////////////////////////////
g_fbLogger.p_eSeverityLevel := E_LogSeverity.Trace;
```



</div>

---