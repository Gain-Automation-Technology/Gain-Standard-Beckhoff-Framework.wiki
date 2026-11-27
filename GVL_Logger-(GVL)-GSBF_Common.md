
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [GVLs](GVLs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/GVLs/GVL_Logger.TcGVL](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/GVLs/GVL_Logger.TcGVL)

# GVL_Logger (GVL)

## Variables


| Name | Type | Init | Description | Used By |
| ---- | ---- | ---- | ----------- | ------- |
| `g_fbLogger` |`FB_LoggerCore`| `` | Common logger |FB_TcpIp_UsageExample, FB_XML, FB_SeqControl, F_sParseBuffer, F_sParseMessage, FB_BaseExt_Statistics, CM_ServoAX8000, CM_ServoStepper, CM_ServoAX5000, CM_Servo_Base, CM_Encoder_Base, CM_ServoEL72XX, CM_Motor_Base, CM_Valve_Base, FB_ProgramError|
| `g_fbIOLogger` |`FB_LoggerCore`| `` | Logger for the IO |FB_AnalogInput, FB_AnalogOutput, FB_DigitalOutput, FB_DigitalInput|
| `g_osrWriteAnalogToLogger` |`BOOL`| `` | Global puls to write analog values to logger |FB_AnalogInput, FB_AnalogOutput|

