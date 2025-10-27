<div style="margin-bottom: 12px;">
  <a href="How-to" style="text-decoration:none;">⬅️ Back to How-to Guides</a>
</div>
<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 8px; margin-bottom: 24px; color: white;">
  <h1 style="margin: 0; color: white; font-size: 28px;">📚 use the logger</h1>
  <p style="margin: 8px 0 0 0; opacity: 0.9; font-size: 16px;">Gain Beckhoff Library - How-to Guide</p>
</div>

<div style="background: #f8f9fa; border-left: 4px solid #28a745; padding: 16px; margin-bottom: 24px;">
  <strong>💡 Quick Navigation</strong><br>
  Use your browser's table of contents (Ctrl+F to search) or the section headers below to quickly jump to specific parts of this guide.
</div>

<div style="max-width: 900px; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; line-height: 1.6;">

___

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
```structured-text
It's possible to route the logger information to files, Twincat output window or the Event logger. Each output can have a different maximal severity level. For example: levels _Error_ and _Fatal_ can be logged to a file and all levels can be logged to the Twincat output window.

## Working principle
The logger exists of a logger core function block _FB_LoggerCore_ this FB is used to send logdata to a an addon who handles the output of the logger. It's possible to add multiple addons to the core logger.

```mermaid
flowchart TD
    A[Program] -->|Message to log| B[g_fbGBL_Logger<br>_FB_LoggerCore_]
    B --> C[File logger<br>_FB_LoggerToFile_]
    B --> D[Output logger<br>_FB_LoggerToOutput_]
```structured-text

# Using the logger
The logger has an internal string builder to build a message to send. To send some log information to the logger can be done:
```pascal
//First initialize the logger with some information of the calling object and the message to log
g_fbGBL_Logger.m_InitLog(
			i_sPosition 	:= __POSITION(),
			i_sPouName	:= __POUNAME(),
			i_sInstance 	:= p_sInstancePath, 
			i_sDescription 	:= 'This is a message');

//Add optional parameter to log. Only when necessary
g_fbGBL_Logger.m_AddStringParam('PrevName',s_sPrevLogStep); 
g_fbGBL_Logger.m_AddIntParam('PrevNr',s_nPrevLogStep); 
g_fbGBL_Logger.m_AddStringParam('ActName',s_sActLogStep); 
g_fbGBL_Logger.m_AddIntParam('ActNr',s_nActLogStep); 
g_fbGBL_Logger.m_AddStringParam('PrevStepTime[s]',TIME_TO_STRING(s_tmPrevLogStepTime));

//Finish string builder and write information to the output logger
g_fbGBL_Logger.m_Finish(i_eSeverity := E_LogSeverity.Debug);

```structured-text

It's also possible to use the logger without the string builder:
```pascal
g_fbGBL_Logger.m_Direct(
			i_sPosition 	:= __POSITION(),
			i_sPouName	:= __POUNAME(),
			i_sInstance 	:= p_sInstancePath,
			i_eSeverity := E_LogSeverity.Debug,
			i_sDescription 	:= 'This is a message');

```structured-text
__POSITION and __POUNAME are new Twincat version 4026 functions. In a 4024 version type a string value.

<font size=5>⚠️</font>Do not write log information every plc cycle. This will overload the Beckhoff system. It's possible to write multiple message in 1 plc scan, but not to many. 

# Adding addons
When the library is used with the default settings, there is no output logger added as addon. With the method _m_AddLogger_ output loggers can be added.

```pascal
VAR
	s_fbOutput_Logger	: FB_LoggerToOutput;
END_VAR

//Call cyclic In the main program
//Only g_fbGBL_Logger has to been called
//g_fbGBL_Logger call internally the addons
GVL_Logger.g_fbGBL_Logger.m_AddLogger(s_fbOutput_Logger);
GVL_Logger.g_fbGBL_Logger();
```structured-text
## File logger
The file logger write the logging to a file. It's possible to create every day, week or month a new file. Old files are automatically removed after xx days.
### Example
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

GVL_Logger.g_fbGBL_Logger.m_AddLogger(s_fbFile_Logger);
```structured-text
## Output logger
The output logger write log information to the Error list window of Twincat.
### Example

<div style="background: #fff3cd; border: 1px solid #ffeaa7; border-radius: 6px; padding: 12px; margin: 16px 0;">
  📷 <strong>Image Reference</strong><br>
  <em>This guide contains visual content from the original documentation.<br>
  Please refer to the TwinCAT project or contact the development team for screenshots.</em>
</div>

```pascal
VAR
	s_fbOutput_Logger	: FB_LoggerToOutput;
END_VAR

s_fbOutput_Logger.p_eSeverityLevel := E_LogSeverity.Debug;
s_fbOutput_Logger.p_sCfgSeparationChars := ';';

GVL_Logger.g_fbGBL_Logger.m_AddLogger(s_fbOutput_Logger);
```structured-text
## Event logger
The event logger write log information to the Twincat event logger.
### Example

<div style="background: #fff3cd; border: 1px solid #ffeaa7; border-radius: 6px; padding: 12px; margin: 16px 0;">
  📷 <strong>Image Reference</strong><br>
  <em>This guide contains visual content from the original documentation.<br>
  Please refer to the TwinCAT project or contact the development team for screenshots.</em>
</div>

```pascal
VAR
	s_fbTcEvent_Logger	: FB_LoggerToTcEvent;
END_VAR

s_fbTcEvent_Logger.p_eSeverityLevel := E_LogSeverity.Debug;
s_fbTcEvent_Logger.p_sCfgSeparationChars := ',';

GVL_Logger.g_fbGBL_Logger.m_AddLogger(s_fbTcEvent_Logger);
```structured-text

# Severity
The maximum severity can be set for each logger and the core logger. The severity can be changed in the cycle of the program. This use full to log only debug data for a specific piece of code.

## Example
```pascal
s_fbOutput_Logger.p_eSeverityLevel := E_LogSeverity.Debug;
s_fbFile_Logger.p_eSeverityLevel := E_LogSeverity.Error;
GVL_Logger.g_fbGBL_Logger.p_eSeverityLevel := E_LogSeverity.Trace;

//Write to Output logger and NOT to file
g_fbGBL_Logger.m_Direct(i_eSeverity := E_LogSeverity.Debug)

//Write to Output logger and to file
g_fbGBL_Logger.m_Direct(i_eSeverity := E_LogSeverity.Error)

/////////////////////////////////////
//Change global severity level
/////////////////////////////////////
GVL_Logger.g_fbGBL_Logger.p_eSeverityLevel := E_LogSeverity.Error;

//Write to NOT Output logger and NOT to file
g_fbGBL_Logger.m_Direct(i_eSeverity := E_LogSeverity.Debug)

//Write to Output logger and to file
g_fbGBL_Logger.m_Direct(i_eSeverity := E_LogSeverity.Error)

/////////////////////////////////////
//Change global severity level back to Trace
/////////////////////////////////////
GVL_Logger.g_fbGBL_Logger.p_eSeverityLevel := E_LogSeverity.Trace;
```structured-text



</div>

---

<div style="background: #f1f8ff; border: 1px solid #c5d6e8; border-radius: 6px; padding: 16px; margin-top: 32px;">
  <strong>📖 Need more help?</strong><br>
  <ul style="margin: 8px 0 0 0; padding-left: 20px;">
    <li>Check other <a href="../How-to.md">How-to guides</a></li>
    <li>Browse the <a href="../Home.md">library documentation</a></li>
    <li>Review the <a href="../Gain-PLC-Standard.md">PLC standards</a></li>
  </ul>
</div>