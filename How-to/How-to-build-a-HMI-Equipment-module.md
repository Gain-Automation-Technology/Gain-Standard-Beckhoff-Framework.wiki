<div style="margin-bottom: 12px;">
  <a href="How-to" style="text-decoration:none;">⬅️ Back to How-to Guides</a>
</div>
<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 8px; margin-bottom: 24px; color: white;">
  <h1 style="margin: 0; color: white; font-size: 28px;">📚 build a HMI Equipment module</h1>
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
- [How to](#how-to)
  - [Declarations](#declarations)
  - [Calls](#calls)
    - [CMs](#cms)
    - [Other HMI functions](#other-hmi-functions)
___
# Introduction
This wiki describes how to build the HMI part of an Equipment Module(EM) based on the HMI_EM_Template_Gain. The assumption is that the Gain HMI is being used...
___
# How to
## Declarations
Declare the following at equipment declaration table:
- HMI part of Control Modules (HMI_CMs) (these are of a type which starts with 'HMI_CM_'). Check the EM for the list of CMs.
- Other variables which you want to show on the HMI. Declare these as HMI functions (See for full list of HMI functions at [HMI](GBL_HMI-library)).

Example declarations at equipment:
```Pascal
VAR
// Hmi Control Modules 
	s_hmiCmAxis1		: HMI_CM_Servo_Gain;
	s_hmiCmValve1		: HMI_CM_Valve_Gain;
	s_hmiCmMotorDol1	: HMI_CM_MotorDol_Gain;
	
// Other hmi
	s_fbHmiLedRun		: FB_HmiLed;
	s_fbHmiBtnStart		: FB_HmiButton;
END_VAR
```

## Calls
### CMs
Call all HMI part of Control Modules at the method m_Hmi.
Example:
```Pascal
// Control modules
// Servo - Axis 1
s_hmiCmAxis1(
	i_itfModule	:= s_cmServoAxis1, 
	i_eCfgMoveAbs	:= E_HMI_CM_SERVO_MoveAbsMode_Direction.MoveToModuloPosShortestWay);

// Valve - WaterInlet
s_hmiCmWaterInlet(i_itfModule := s_cmWaterInlet);

// MotorDOL - Belt motor
s_hmiCmBelt(i_itfModule:= s_cmBelt);
```
### Other HMI functions
Call the declared other HMI functions such as FB_HmiButton and FB_HmiLed.

Example FB_HmiButton:
```Pascal
// Call Start button
s_fbBtnStart(
	i_bEnable	:= i_bAlwControl,
	i_bProcessState	:= s_itfCM_Belt.p_bStaMovingFwd);

// Do action with button state
IF s_fbBtnStart.q_bStateOsr THEN
	s_cmBelt.m_StartFwd();	
END_IF
```

Example FB_HmiLed
```Pascal
// Run led
s_fbLedRun(
	i_bEnable	:= TRUE, 
	i_bInvisible	:= FALSE,
	i_eLedColor	:= SEL(s_itfCM_Belt.p_bStaMovingFwd,E_Hmi_Color.DarkGrey,E_Hmi_Color.Green),
	q_nHmiLed	=> );
```

</div>
---
---