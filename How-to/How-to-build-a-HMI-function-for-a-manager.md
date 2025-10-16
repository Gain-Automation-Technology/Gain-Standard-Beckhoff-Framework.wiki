<div style="margin-bottom: 12px;">
  <a href="../How-to" style="text-decoration:none;">⬅️ Back to How-to Guides</a>
</div>
<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 8px; margin-bottom: 24px; color: white;">
  <h1 style="margin: 0; color: white; font-size: 28px;">📚 build a HMI function for a manager</h1>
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
This page describes how to add HMI functionality to a manager. For this wiki is the GBL_HMI library used.

## Basic principles
The HMI function assigns it self to the manager. Then the manager calls all the HMI methods as if it are the managers methods.

## HMI function needs:
- Extension of _FB_HMI_Base_
- Local interface variable, for example, _s_itfCM_MotorDol_ of the type _ITF_CM_MotorDol_

## Manager needs:
- Implementation of _ITF_Hmi_ModuleBase_.
- Methode _m_AddHmi_.
- Local variable _s_itfHmi_ of the type _ITF_Hmi_Base_.
- Implementation of an interface which consist all methods and properties needed by the HMI. For example _ITF_CM_MotorDol_.

## Connection between HMI function and a manager
The connection between the HMI function and a manager is created by the interface _ITF_Hmi_ModuleBase_. 
At the call of the HMI function, it gets the basic interface from the manager: `GVL_Area100.g_fbHmiMachCtrlsManager(i_itfModule := GVL_Area100.g_fbMachCtrlsManager);`. 

The HMI function calls, at the manager, the method _m_AddHmi_. By doing this, the manager has now access to the HMI methods _m_HmiControl_ and _m_HmiUpdateStates_, which it will call every PLC cycle. 

The HMI function still needs data from the manager. This is achieved by upgrading the interface  _ITF_Hmi_ModuleBase_ to _ITF_CM_MotorDol_. 
The methods _m_HmiControl_ and _m_HmiUpdateStates_ will contain all HMI functionality needed for the manager.
___
# How to
## manager
- Make sure that the manager meet the needs as described in the chapter __Introduction__.__Module needs__.
- Implementation of _m_AddHmi_. 
Declaration and code example:
```Pascal
METHOD m_AddHmi : BOOL
VAR_INPUT	
	i_itfHmi : ITF_Hmi_Base; // Hmi interface
END_VAR
s_itfHmi := i_itfHmi;
m_AddHmi := s_itfHmi = i_itfHmi;
```structured-text
- Implementation of _m_Main_. Call the HMI methods.
For example:
```Pascal
// Call HMI control method
IF s_itfHmi <> 0 THEN
	s_itfHmi.m_HmiControl(i_bAlwControl := s_bAlwManualControl);
END_IF
// Call HMI status method
IF s_itfHmi <> 0 THEN
	s_itfHmi.m_HmiUpdateStates();
END_IF
```structured-text

## HMI function
- Create a new function block, which extends _FB_HMI_Base_. Name it, for example, _HMI_CM_MotorDol_Gain_.
- Declare the local variable of the interface used by the manager. For example: `s_itfCM_MotorDol : ITF_CM_MotorDol;`.
- Declare HMI objects such as buttons and leds. For example:
```Pascal
// Hmi objects 
	// Hmi buttons
	s_fbBtnStartFwd		: FB_HmiButton;	// HMI button to start the motor in forward direction.
	s_fbBtnStartRev		: FB_HmiButton;	// HMI button to start the motor in reverse direction.
	s_fbBtnStop		: FB_HmiButton;	// HMI button to stop the motor	
	s_fbBtnStatisticsReset	: FB_HmiButton;	// HMI button to reset all statistic data	
	// Hmi leds
	s_fbLedRun		: FB_HmiLed;	// HMI Led run
	// Hmi Alarms
	s_fbAlarmHandlersHmi	: ARRAY[1..c_nMaxHandlersPerCollector] OF FB_AlarmHandler_HmiGain; // HMI Alarm handlers
```structured-text
- First upgrade the interface from the manager and then call the base function at the function block it self. For example:
```Pascal
// Upgrade the base-interface
IF NOT __QUERYINTERFACE(i_itfModule, s_itfCM_MotorDol) THEN
	RETURN;
END_IF

// Call base function
SUPER^();
```structured-text
- Write control statements at _m_HmiControl_. 
  - Note that the interface connection must be checked first. 
  - Note that _i_bAlwControl_ is active when _i_bAlwManualCtrl_ AND _i_bReqEnable_ are active at the manager (when using a GBL library base function, such as _FB_CM_Base_, FB_EM_Base or _FB_UN_Base_.

  For example:
```Pascal
// Check for connected interface
IF s_itfCM_MotorDol = 0 THEN
	RETURN;
END_IF

// Call base function
SUPER^.m_HmiControl(i_bAlwControl := i_bAlwControl);

// Call HMI control objects
s_fbBtnStartFwd(
	i_bEnable	:= i_bAlwControl,
	i_bProcessState	:= s_itfCM_MotorDol.p_bStaMovingFwd);

s_fbBtnStartRev(
	i_bEnable	:= i_bAlwControl,
	i_bProcessState	:= s_itfCM_MotorDol.p_bStaMovingRev);
	
s_fbBtnStop(
	i_bEnable	:= i_bAlwControl,
	i_bProcessState	:= s_itfCM_MotorDol.p_bStaStandstill);
	
s_fbBtnStatisticsReset(
	i_bEnable	:= TRUE,
	i_bProcessState	:= s_fbBtnStatisticsReset.q_bState);

// Execute HMI actions
IF s_fbBtnStop.q_bStateOsr THEN
	s_itfCM_MotorDol.m_Stop();
ELSIF s_fbBtnStartFwd.q_bStateOsr THEN
	s_itfCM_MotorDol.m_StartFwd();
ELSIF s_fbBtnStartFwd.q_bStateOsr THEN
	s_itfCM_MotorDol.m_StartRev();
ELSIF s_fbBtnStatisticsReset.q_bStateOsr THEN
	s_itfCM_MotorDol.m_StatisticsReset();
END_IF
```structured-text

- Write status statements at _m_HmiUpdateStates_. Note that the interface connection must be checked first. 
For example:
```Pascal
// Check for connected interface
IF s_itfCM_MotorDol = 0 THEN
	RETURN;
END_IF

// Call base function
SUPER^.m_HmiUpdateStates();

// HMI statuses
s_fbLedRun(
	i_bEnable	:= s_itfCM_MotorDol.p_bStaMovingFwd OR s_itfCM_MotorDol.p_bStaMovingRev, 
	i_bInvisible:= FALSE,
	i_eLedColor	:= E_Hmi_Color.Green,
	q_nHmiLed	=> );

//Alarms
FOR s_nIndex := 1 TO s_itfCM_MotorDol.p_itfAlarmCollector.p_nStaNrOfAlarmHandlers DO
	IF s_itfCM_MotorDol.p_itfAlarmCollector.p_itfAlarmHandlers[s_nIndex] <> 0 THEN
		s_fbAlarmHandlersHmi[s_nIndex](i_itfAlarmHandler := s_itfCM_MotorDol.p_itfAlarmCollector.p_itfAlarmHandlers[s_nIndex]);
	END_IF
END_FOR
```structured-text
## Call of HMI function
- Call the HMI function after the call of the manager.
Example:
```Pascal	
// Machine controls manager - HMI
GVL_Area100.g_fbHmiMachCtrlsManager(
	i_itfModule	:= GVL_Area100.g_fbMachCtrlsManager, 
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