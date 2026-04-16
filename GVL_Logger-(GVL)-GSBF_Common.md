
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [GVLs](GVLs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/GVLs/GVL_Logger.TcGVL](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/GVLs/GVL_Logger.TcGVL)

# GVL_Logger (GVL)

## Variables


| Name | Type | Init | Description | Used By |
| ---- | ---- | ---- | ----------- | ------- |
| `g_fbLogger` |`FB_LoggerCore`| `` | Common logger |FB_XML, FB_SeqControl, FB_TcpIp_UsageExample, FB_BaseExt_Statistics, F_sParseBuffer, F_sParseMessage, FB_ProgramError, CM_ServoEL72XX, CM_ServoAX8000, CM_ServoAX5000, CM_Encoder_Base, CM_ServoStepper, CM_Servo_Base, CM_Valve_Base, CM_Motor_Base|
| `g_fbIOLogger` |`FB_LoggerCore`| `` | Logger for the IO |FB_AnalogInput, FB_DigitalInput, FB_DigitalOutput, FB_AnalogOutput|
| `g_osrWriteAnalogToLogger` |`BOOL`| `` | Global puls to write analog values to logger |FB_AnalogInput, FB_AnalogOutput|

