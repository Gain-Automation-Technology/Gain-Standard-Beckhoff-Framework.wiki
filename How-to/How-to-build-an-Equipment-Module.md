<div style="margin-bottom: 12px;">
  <a href="How-to" style="text-decoration:none;">⬅️ Back to How-to Guides</a>
</div>
<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 8px; margin-bottom: 24px; color: white;">
  <h1 style="margin: 0; color: white; font-size: 28px;">📚 build an Equipment Module</h1>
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
  - [Start](#start)
  - [EM_xxx declaration table](#em_xxx-declaration-table)
  - [DUTs](#duts)
    - [ITF_EM_xxx](#itf_em_xxx)
    - [ST_EM_xxx_Config](#st_em_xxx_config)
    - [Allow manual control](#allow-manual-control)
  - [Enable of the EM](#enable-of-the-em)
  - [Disable all alarms at once](#disable-all-alarms-at-once)
  - [Simulation](#simulation)
  - [Usage of (basic) methods of EM_xxx](#usage-of-basic-methods-of-em_xxx)
    - [&#95;m_Alarms](#95m_alarms)
    - [&#95;m_Init](#95m_init)
    - [&#95;m_Inputs](#95m_inputs)
      - [Module inputs](#module-inputs)
      - [Hardware inputs](#hardware-inputs)
    - [&#95;m_Outputs](#95m_outputs)
      - [Module outputs](#module-outputs)
      - [Hardware outputs](#hardware-outputs)
    - [&#95;m_Modules](#95m_modules)
    - [&#95;m_Statistics](#95m_statistics)
    - [&#95;m_Logic](#95m_logic)
  - [Usage of (PackML) methods of EM_xxx](#usage-of-packml-methods-of-em_xxx)

# Introduction
This wiki describes how to build an Equipment Module(EM) based on the EM_Template. The Gain HMI is being used for this 'how to'.
# How to 
## Start
Duplicate the EM_Template folder (including files) and rename 'Template' of the folder and files to an useful and unique name. In this wiki; the EM is called 'xxx'.
Declare this new EM in a GVL with the Area name. For example: `GVL_Area100 ` has the declaration of `g_emXxx : EM_XXX`. The EM (same as units and managers) should be declared globally to prevent 'online change' issues. 

## EM_xxx declaration table
Declare all:
- Configuration struct as `s_stConfig : ST_EM_xxx_Config;`
- Control Modules (CMs) (these are of a type which starts with 'CM_'),
- Sub Equipment Modules (sub-EMs) (these are of a type which starts with 'EM_'),
- Digital inputs (these are of the type 'FB_DigitalInput'),
- Analog inputs (these are of the type 'FB_AnalogInput'),
- Digital outputs (these are of the type 'FB_DigitalOutput'),
- Analog outputs (these are of the type 'FB_AnalogOutput'),
- Alarms (these are of the type 'FB_AlarmHandler')

These should be available from the design document.
Example declaration:
```pascal
// Config Struct
	s_stConfig		: ST_EM_LogicExample1_Config;
	
// Control modules
	s_cmVirtualMaster	: CM_Servo_Virtual;
	s_cmAxis1		: CM_Servo_Virtual;
	s_cmAxis1Cam		: CM_Servo_CammingAddon(s_cmAxis1);
	s_cmAxis1Fly		: CM_Servo_FlyingSawAddon(s_cmAxis1);
	s_cmValve1		: CM_Valve;
	s_cmMotorDol1		: CM_MotorDol;
	
// Inputs
	s_fbDiSensorPos1	: FB_DigitalInput;
	
// Outputs
	s_fbDoMachineX_Start	: FB_DigitalOutput;
	
// Alarms
	s_AlmFailure1		: FB_AlarmHandler;
	s_AlmFailure2		: FB_AlarmHandler;
```

## DUTs
### ITF_EM_xxx
Add properties to the EM-interface needed at the HMI_EM_xxx_Gain block, so it can be showed at the HMI. This usually includes the interfaces of all CMs.
Example:
![image.png](.attachments/Images/image-8d40dc56-4d65-49fa-84e5-99de70e28d07.png)

### ST_EM_xxx_Config
Add configuration variables and structs which:
- must be editable during runtime by operator,
- structs from lower level functions (like CM's, IO functions and alarms) which may have the incorrect default values.

### Allow manual control
Write 's_bAlwManualControl', so manual control from HMI is allowed. Preferred location is at the method _m_Logic.
For example:
```pascal
// Allow manual control from HMI when the actual mode is 'Manual' and actual state is 'Execute'
s_bAlwManualControl := s_fbPackML.p_eActMode = E_PackML_Mode.Manual AND s_fbPackML.p_eActState = E_PackML_State.Execute;
```

## Enable of the EM
An EM can be enabled/disabled by _s_bStaEnable_, which is set by _i_bReqEnable_. This input does nothing by default, but can be used to:
- Disable the alarm collector, so alarms are not changing PackML state and alarms can not be activated.
- Disable the PackML, so the PackML methods like __m_Execute_ and __m_Starting_ are never called even when those states are active.

For example at __m_Logic_:
```pascal
// Allow alarming when module is enabled
s_bReqAlarmCollector_Enable := s_bStaEnable;

// Allow PackML when module is enabled. 
s_fbPackML.p_bCfgEnabled := s_bStaEnable;
```

## Disable all alarms at once
Write 's_bReqAlarmCollector_Enable', so the alarm collector can disable all alarm handlers when this variable is inactive. Preferred location is at the method _m_Logic. Default value of 's_bReqAlarmCollector_Enable' is TRUE;
For example:
```pascal
// Disable all alarm handlers when the EM is disabled.
s_bReqAlarmCollector_Enable:= s_bStaEnable;
```

## Simulation
To implement simulation use the following variables:
- `s_bStaSimulationOn : BOOL; // Simulation is active`; When the EMs input i_bReqSimulationOn is active, then this variable is active.
- `s_bOsrSimulationOff : BOOL; // One cycle active after simulation has turned off`; When the EMs input i_bReqSimulationOn is turns inactive, then this variable is one cycle active. This can be used to turn off simulation.

To set a CM in simulation use `s_bStaSimulationOn`, so when the EMs input
To set a 

## Usage of (basic) methods of EM_xxx
Place the following methods in the folder 'Basic' of the EM, if applicable.

### &#95;m_Alarms
The declared alarms should be called in the method _m_Alarms.
For example:
```pascal
// Failure 1 - Alarm is set by variables at i_bCmdSet.
s_stConfig.stAlmFailure1.eAction := E_Alarm_Actions.Abort;
s_stConfig.stAlmFailure1.tmDelay := T#1S;
s_AlmFailure1(
	i_bCmdSet	:= q_bStaEnabled 
				AND s_fbDiSensorPos1.q_bStaInput 
				AND s_bStaStateOfSomething,
	i_rstConfig	:= s_stConfig.stAlmFailure1,
	i_itfAlarmCollector := s_fbAlarmCollector);
```
or for example:
```pascal
// Failure 1 - Alarm is set at a sequencer by m_CmdSet.
s_AlmFailure1(
	i_rstConfig	:= s_stConfig.stAlmFailure1,
	i_itfAlarmCollector := s_fbAlarmCollector);
``` 
**NOTE:** This method must call the base _m_Alarms, otherwise the alarmcollecting is not working. So add at the first line: `SUPER^._m_Alarms();`
**NOTE:** All alarms should be disabled when the module is disabled: `i_rstConfig.stAlmThermal.bEnable := i_bReqEnable;`

### &#95;m_Init
If the module has some variables which must be initialized when the PLC get in to run mode, then add _m_Init to the EM_xxx and place the initializations here.
For example:
```pascal
// Alarms
	//Failure 1
	s_stConfig.stAlmFailure1.bAutoReset := TRUE;

// Control modules
	// Motor DOL 1
	s_stConfig.stCmMotorDol1.stAlarmCollector.eSubstituteActionForPackML_Abort := E_Alarm_Actions.Stop;

	// Sensor at position 1
	s_stConfig.stDiSensorPos1.bCfgInvert	:= TRUE; // This setting is not accessible from HMI
	s_stConfig.stDiSensorPos1.tmOnDelay	:= T#50MS; // This setting is not accessible from HMI
```
**NOTE:** This method must call the base _m_Init. So add at the first line: `SUPER^._m_Init();`

### &#95;m_Inputs
If the module has hardware digital or analog inputs or the module has module inputs which needs specific actions, then add the method _m_Inputs to the EM_xxx.

#### Module inputs
A specific action of a module inputs is copying it to a local variable. For example:
```pascal
// Status Next door is locked
s_bStaNextDoor_Locked := i_stComm_FromEmNextDoor.Status.bStaLocked;
```

#### Hardware inputs
All calls of digital and analog inputs are executed at this method, including simulation.
For example:
```pascal
// Simulation
IF s_bStaSimulationOn THEN
	s_fbDiSensorPos1.m_SimulationOn(i_bValue := TRUE);
ELSIF s_bOsrSimulationOff THEN
	s_fbDiSensorPos1.m_SimulationOff();
END_IF

// Sensor at position 1
s_stConfig.stDiSensorPos1.bCfgInvert	:= TRUE; // This setting is not accessible from HMI
s_stConfig.stDiSensorPos1.tmOnDelay	:= T#50MS; // This setting is not accessible from HMI
s_fbDiSensorPos1(i_rstConfig := s_stConfig.stDiSensorPos1);
```
**NOTE:** This method must call the base _m_Inputs. So add at the first line: `SUPER^._m_Inputs();`

### &#95;m_Outputs
If the module has hardware digital or analog outputs or the module has module outputs which needs specific actions, then add the method _m_Outputs to the EM_xxx.

#### Module outputs
A specific action of a module outputs is copying it from a local variable. For example:
```pascal
// Status Door is locked
q_stComm_ToEmPreviousDoor.Status.bStaLocked := s_bStaDoor_Locked;
```

#### Hardware outputs
All calls of digital and analog outputs are executed at this method.
For example:
```pascal
// Simulation
IF s_bStaSimulationOn THEN
	s_fbDoMachineX_Start.m_SimulationOn();
ELSIF s_bOsrSimulationOff THEN
	s_fbDoMachineX_Start.m_SimulationOff();
END_IF

// Machine X: Start signal
s_stConfig.stDoMachineX_Start.bCfgInvert := FALSE;
s_fbDoMachineX_Start(
	//i_bReqOutput	:= , // Set at sequencers 
	i_rstConfig	:= s_stConfig.stDoMachineX_Start);
```
**NOTE:** This method must call the base _m_Outputs. So add at the first line: `SUPER^._m_Outputs();`

### &#95;m_Modules
If the module has sub-EMs or CMs, then add the method _m_Modules to the EM_xxx.
All calls of sub-EMs and CMs are executed at this method.
For example:
```pascal
// Valve 1
s_stConfig.stCmValve1.stAlarmCollector.eSubstituteActionForPackML_Abort := E_Alarm_Actions.NoAction;
s_stConfig.stCmValve1.stHardware.nCfgFeedbackOff := 0;
s_stConfig.stCmValve1.stAlmBothOn.tmDelay	:= T#100MS;
s_cmValve1(
	i_bReqEnable		:= s_bStaEnable, 
	i_bReqReset		:= i_bReqReset,
	i_bAlwManualCtrl	:= s_bAlwManualControl,
	i_bReqSimulationOn	:= s_bStaSimulationOn,
	i_rstConfig		:= s_stConfig.stCmValve1);

// Motor DOL 1
s_cmMotorDol1(
	i_bReqEnable		:= s_bStaEnable, 
	i_bReqReset		:= i_bReqReset, 
	i_bAlwManualCtrl	:= s_bAlwManualControl,  
	i_bReqSimulationOn	:= s_bStaSimulationOn,
	i_rstConfig		:= s_stConfig.stCmMotorDol1);
	
// Motor DOL with analog position feedback 1
s_cmMotorDolAF1(
	i_bReqEnable		:= s_bStaEnable, 
	i_bReqReset		:= i_bReqReset, 
	i_bAlwManualCtrl	:= s_bAlwManualControl, 
	i_bReqSimulationOn	:= s_bStaSimulationOn,
	i_rstConfig		:= s_stConfig.stCmMotorDolAF1.stCmMotorDol,
	i_rstConfig_AF		:= s_stConfig.stCmMotorDolAF1);	
```
**NOTE:** This method must call the base _m_Modules. So add at the first line: `SUPER^._m_Modules();`

### &#95;m_Statistics
If the module has statistics like counters, then add the method _m_Statistics to the EM_xxx.
All statistics are calculated / counted are executed at this method.
For example:
```pascal
// Running times
// Motor Dol 1
s_fbRunningTime_MotorDol1(
	i_bCmdReset	:= s_bCmdResetStatistics,
	i_bStaRunning	:= NOT s_cmMotorDol1.q_bStaStandstill);
```
**NOTE:** This method must call the base _m_Statistics . So add at the first line: `SUPER^._m_Statistics ();`

### &#95;m_Logic
If the module has calculations or logic which needs to be executed independent of state and/or mode (and is not part of any above methods), then add the method _m_Logic to the EM_xxx.
All calculations or logic which needs to be executed independent of state and mode are executed at this method.
For example:
```pascal
// Allow manual control from HMI when the actual mode is 'Manual' and actual state is 'Execute'
s_bAlwManualControl	:= s_fbPackML.p_eActMode = E_PackML_Mode.Manual 
			AND s_fbPackML.p_eActState = E_PackML_State.Execute;

// Status updated in every mode and every state
s_bStaStateOfSomething := s_cmValve1.q_bStaOff AND s_cmAxis1.q_bStaInPos;
s_osrStateOfSomething(CLK := s_bStaStateOfSomething);
```
**NOTE:** This method must call the base _m_Logic, otherwise the PackML states are not working. So add at the first line: `SUPER^._m_Logic ();`

## Usage of (PackML) methods of EM_xxx
Place (a selection of) the following methods in the folder 'OMAC PackML' of the EM (only when statements needs to be added):
_m_Aborted
_m_Aborting
_m_Clearing
_m_Completed
_m_Completing
_m_Execute
_m_Held
_m_Holding
_m_Idle
_m_Resetting
_m_Starting
_m_Stopped 
_m_Stopping
_m_Suspended
_m_Suspending 
_m_Unholding
_m_Unsuspending
These methods should contain only statements which needs to be executed in a specific state (and mode). 
Some best practices:
- These methods should NOT call their base method.
- Often a sequencer is best practice. More info on how to build a sequence? Check [this](/5_Auxiliary-Sequence-GBL). 
Example call of the sequencer in PackML methods:
```pascal
// Sequence controler
s_fbSeqControl(
	i_bReqStart	:= s_fbPackML.p_bStateEntry, 
	i_rnActSeqStep	:= s_eSeqAutoExecute,
	i_sActSeqStep	:= TO_STRING(s_eSeqAutoExecute));

// Place sequencer here
CASE s_eSeqAutoExecute OF
...
END_CASE

// Convert Sequence state to PackML commands
F_SeqControl_PackMLCommands(
	i_rnActSeqStep	:= s_eSeqAutoExecute,
	q_bStaFinished	=> s_fbPackML.p_bStateComplete,
	q_bStaIdle	=> ,
	q_bStaError	=> );
```
- If there are sequences for multiple modes in a single state needed, then create for each mode (per state) a method, for example _m_Execute_Production and _m_Execute_Maintenance. These methods are called from the method _m_Execute like this:
```pascal
// Execute only when in a specific mode
CASE s_fbPackML.p_eActMode OF
	E_PackML_Mode.Production:
		// Execute only when in PRODUCTION mode
		s_fbPackML.p_bStateComplete := _m_Execute_Production();
	E_PackML_Mode.Maintenance:
		// Execute only when in MAINTENANCE mode
		s_fbPackML.p_bStateComplete := _m_Execute_Maintenance();
ELSE
	s_fbPackML.p_bStateComplete:= TRUE;
END_IF
```
- Make sure that _s_fbPackML.p_bStateComplete_ is written at every mode.



</div>
---
---