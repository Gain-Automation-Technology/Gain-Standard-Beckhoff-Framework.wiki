<div style="margin-bottom: 12px;">
  <a href="How-to" style="text-decoration:none;">⬅️ Back to How-to Guides</a>
</div>
<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 8px; margin-bottom: 24px; color: white;">
  <h1 style="margin: 0; color: white; font-size: 28px;">📚 debug a PLC project with GSBF libraries</h1>
  <p style="margin: 8px 0 0 0; opacity: 0.9; font-size: 16px;">Gain Standard Beckhoff Framework - How-to Guide</p>
</div>

<div style="background: #f8f9fa; border-left: 4px solid #28a745; padding: 16px; margin-bottom: 24px;">
  <strong>💡 Quick Navigation</strong><br>
  Use your browser's table of contents (Ctrl+F to search) or the section headers below to quickly jump to specific parts of this guide.
</div>

<div style="max-width: 900px; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; line-height: 1.6;">

## Table Of Contents

- [Introduction](#introduction)
- [How to](#how-to)
  - [Alarms](#alarms)
    - [Which alarms are active?](#which-alarms-are-active)
      - [Per machine (Alarm Manager)](#per-machine-alarm-manager)
      - [Module specific](#module-specific)
    - [How to reset all alarms from PLC?](#how-to-reset-all-alarms-from-plc)
  - [PackML](#packml)
    - [In which state and mode is a specific module?](#in-which-state-and-mode-is-a-specific-module)
    - [In which state and mode are all modules (of an Unit)?](#in-which-state-and-mode-are-all-modules-of-an-unit)
  - [Sequencers](#sequencers)
    - [Which were the last 10 active sequence steps?](#which-were-the-last-10-active-sequence-steps)
  - [TwinCat checks](#twincat-checks)

# Introduction

This 'How to' describes some hint and tips about debugging a PLC program which is using the GSBF libraries.

# How to
## Alarms
### Which alarms are active?
#### Per machine (Alarm Manager)
Check the alarm manager (declared at a GVL). While online do the following:
- Open the GVL (for example _GVL_Area100_).
- Unfold the _FB_AlarmManager_ (g_fbAlarmManager)
- Check how many alarms are active by the number at _s_nIndexList_.
- Unfold the _q_astList_
![image.png](.attachments/Images/image-4b18d673-e533-4f04-8648-1d4b630fd4df.png)
![image.png](.attachments/Images/image-ee9fc9d6-e94b-4e9f-87fe-7b68027aa087.png)

#### Module specific
The easiest way to find out which alarms are active in a module is by do the following:
- Open the module (while online)
- At declaration table, Unfold the _s_fbAlarmCollector_.
- Check how many alarms are active by the number at _s_nIndexList_.
- Unfold the _q_asStaAlarmsActiveList_.
![image.png](.attachments/Images/image-818ec891-b17d-4b67-af67-78b44601e1ea.png)

### How to reset all alarms from PLC?
To reset all alarms at once do the following:
- Open the Alarm manager (while online), this located at GVL_AreaXxx.
- Unfold g_fbAlarmManager.
- Write the variable _s_bCmdResetFromDebug_ to _True_ and to _False_.

## PackML
### In which state and mode is a specific module?
The easiest way to find out in which mode and/or state a module is by doing the following:
- Open the module (while online)
- At declaration table, Unfold the _s_fbPackML_.
- Check the properties _p_xxxxx_.
![image.png](.attachments/Images/image-cb4df539-30d3-4599-a5d1-45f0dda54e73.png)

### In which state and mode are all modules (of an Unit)?
Check the PackML status manager (declared at a GVL). While online do the following:
- Open the GVL (for example _GVL_Area100_).
- Unfold the _FB_PackML_StatusManager_ (g_fbPackMLstatusManager)
- Check how many PackML modules are active by unfolding _s_aitfPackMLinterface_List_.
- Unfold the _q_astPackML_InstancePath_ to now which index is which module.
- Unfold the _q_astPackML_status_ to get the status information
![image.png](.attachments/Images/image-540bed1d-d2eb-4c51-a98b-474e19de42f7.png)
![image.png](.attachments/Images/image-3681c30a-8f2d-4d4a-8794-1a97807bd4d0.png)
![image.png](.attachments/Images/image-5c227856-633a-4e95-bf45-be02208f231e.png)

## Sequencers
### Which were the last 10 active sequence steps?
- Go to the declaration of the FB_SeqControl
- Unfold the FB_SeqControl
- Unfold s_astSeqStepHistory
- Unfold s_astSeqStepHistory[1]. 

Array index 1 is the actual active sequence step. Array index 2 was the previous active sequence step.
![image.png](./.attachments/TwinCatOnline_FbSeqControl.png)

## TwinCat checks
If the Beckhoff TwinCat checks are available in the project (just as in the Gain example project) then check regularly if the counters of these checks are all at zero. If not, then a mistake is made in the programming which is advised to be corrected.



</div>
---
---