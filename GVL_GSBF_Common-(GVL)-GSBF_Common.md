
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [GVLs](GVLs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/GVLs/GVL_GSBF_Common.TcGVL](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/GVLs/GVL_GSBF_Common.TcGVL)

# GVL_GSBF_Common (GVL)

## Variables


| Name | Type | Init | Description | Used By |
| ---- | ---- | ---- | ----------- | ------- |
| `g_fbSystem` |`FB_System`| `` | System variables like clock, triggers, etc. |FB_ProgramBase, FB_RunningTime, CM_MotorDol_AF|
| `g_fbProgramError` |`FB_ProgramError`| `` | Some programerror is activated. See Twincat output for details |FB_ProgramBase, F_ProgramError_Set, F_ProgramError_Reset|
| `g_nLanguageId` |`INT`| `1033` | Translation id, can be used to get eventtranslation |FB_AlarmHandler|

