
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# 4 Control Modules-GBL / Motor-GBL / CM MotorVFD-GBL / CM Motor VFD Lenze i5xx-GBL (GBL)

## Implementation
📖 **Related POU:** [CM_MotorVFD_Lenze_i5xx](CM_MotorVFD_Lenze_i5xx-(POU)-GBL)
___
# Introduction
The motor VFD Lenze i5xx are mainly used to control motors which are controlled by a Lenze i550 frequency drive by ethercat. 
This CM writes the motor and drive parameters in the drive in such away that, by default, no parameter has to be set manually at the drive, these parameters are available in the configuration struct. Extra motor and drive parameters can be added.

## Available motor parameters
By default the following motor parameters are available:
| **Name**   | **Minimal value** | **Maximum value** | **Parameter number** | **parameter sub-nr** | ** Nr of bytes ** | **Scaling factor** |
|:------------|:-----------:|:-----------:|:----------------:|:----------------:|:----------------:|:----------------:|
|Rated Power [kW] | 0.0|  655.35 | 16#2C01 | 6 | 2 | 100|
|Rated motor Speed (without gearbox)[rpm] | 50.0 | 50_000 | 16#2C01 | 4 | 2 | 1|
|Rated Current [A] | 0.001 | 500.00 | 16#6075 | 0 | 4 | 1000 |
|Rated Voltage [V] | 0.0 | 65_535.0 | 16#2C01 | 7 | 2 | 1 |
|Rated Frequency [Hz] | 1.0 | 1_000.0 | 16#2C01 | 5 | 2 | 10 |
|Cosine Phi | 0.00 | 1.00 | 16#2C01 | 8 | 2 | 100 |
|Max motor speed (without gearbox)[rpm] | 0.0|  480_000 | 16#6080 | 0 | 4 | 1 |
|Acceleration time [s] | 0.0 | 3600.0 | 16#2917| 8 | 2 | 10 |
|Decceleration time [s] | 0.0 | 3600.0 | 16#2918 | 8 | 2 | 10 |
**Note:** The values are NOT set, this must be done (at the EM) before the function is called for the first time.


## Available drive parameters
By default the following drive parameters are available:
| **Name**   | **Parameter number** | **parameter sub-nr** | ** Nr of bytes ** | **Default value** |
|:-----------|:--------------------:|:--------------------:|:-----------------:|:-----------------:|
| Network Enable | 16#2631 | 37 | 1 | 1 |
| Default Frequency setpoint (set to Network) | 16#2860 | 1 | 1 | 5 |
| Set drive enable to TRUE instead of connected to Digital input 1 | 16#2631 | 2 | 1 | 1 |
| Configure Control word bit 0 as &#34;Disable Inverter&#34; | 16#400E | 1 | 1 | 1 |
| Configure Control word bit 1 as &#34;Release Holding Brake&#34; | 16#400E | 2 | 1 | 49 |
**Note:** The values are by default set that the drive is controlled by EtherCat.
___
# When to use this function
Use this function when an EM haves hardware like a Lenze i5xx frequency drive.
___
# Hardware
## Get the device description file from Lenze
The device description files (XML&#39;s can be found on the lenze website. Search there for &#39;ESI i550&#39;. The firmware version of the drive is also in the name of the device description file.

## Add box to I/O
At the I/O, add a box of the correct lenze drive type. 
![image.png](/.attachments/CM_MotorVFD_Lenze_i5xx_HW/CM_MotorVFD_Lenze_i5xx_HW1.png)
![image.png](/.attachments/CM_MotorVFD_Lenze_i5xx_HW/CM_MotorVFD_Lenze_i5xx_HW2.png)

## Configure the box
The &#39;Process Data&#39; of the box must be setup correctly for the inputs and outputs. Set it up as in the pictures below:
![image.png](/.attachments/CM_MotorVFD_Lenze_i5xx_HW/CM_MotorVFD_Lenze_i5xx_HW4.png)
![image.png](/.attachments/CM_MotorVFD_Lenze_i5xx_HW/CM_MotorVFD_Lenze_i5xx_HW3.png)

## Linking the box to the CM
Link the box to the CM as in the picture below:
![image.png](/.attachments/CM_MotorVFD_Lenze_i5xx_HW/CM_MotorVFD_Lenze_i5xx_HW5.png)
___
# How to implement this function
## Declaration and Call
Declare this function in an EM (See [How to build an Equipment Module](How-to-build-an-Equipment-Module) for more info.)
This function should be called in the EM in the method _m_Modules.
For example
```Pascal
// Ventilator motor with Lenze i550 drive
s_cmVentilator(
	i_bReqEnable			:= s_bStaEnable, 
	i_bReqReset			:= s_fbAlarmCollector.q_bReqReset, 
	i_bAlwManualCtrl		:= s_bAlwManualControl, 
	i_bReqSimulationOn		:= s_bStaSimulationOn,
	i_itfAlarmCollector_Parent	:= s_fbAlarmCollector,  
	i_stConfig			:= s_stConfig.stCmVentilator);
```
_i_stConfig_ is the link to the configuration data of this motor. This data is declared in the configuration struct of the EM. (See [How to build an Equipment Module](How-to-build-an-Equipment-Module) for more info.)
_All other inputs_ see [Base](4_Control_Modules-Base-GBL) for more information.

At the configuration struct is availability to setup all drive parameters per drive with the variable `astDriveParameters`. Notice that the number of parameters, for all drives at once, can be changed at the library at `Param_Machine.c_CmMotorVfdLenzeI5xx_NrOfDriveParams`. See [here](How-to-change-the-value-of-constants-in-a-library-\(parameter-list\)) how to change this value.
Set the configuration in the _m_Init
Example:
```Pascal
// Ventilator motor with Lenze i550 drive
s_stConfig.stCmVentilator.bAllowReverse := TRUE;
// Motor params to drive
s_stConfig.stCmVentilator.astMotorParameter[0].fLocalPar := 0.81;	// [kW] Rated Power		
s_stConfig.stCmVentilator.astMotorParameter[1].fLocalPar := 1375.0;     // [rpm] Rated Speed		
s_stConfig.stCmVentilator.astMotorParameter[2].fLocalPar := 0.51;       // [A] Rated Current		
s_stConfig.stCmVentilator.astMotorParameter[3].fLocalPar := 400.0;      // [V] Rated Voltage		
s_stConfig.stCmVentilator.astMotorParameter[4].fLocalPar := 50.0;       // [Hz] Rated Frequency	
s_stConfig.stCmVentilator.astMotorParameter[5].fLocalPar := 0.65;       // [] Cosine Phi			
s_stConfig.stCmVentilator.astMotorParameter[6].fLocalPar := 3000.0;     // [rpm] Max Speed				
s_stConfig.stCmVentilator.astMotorParameter[7].fLocalPar := 5.0;     // [s] Acceleration time
s_stConfig.stCmVentilator.astMotorParameter[8].fLocalPar := 5.0;     // [s] Decceleration time
// Drive params to drive
s_stConfig.stCmVentilator.astDriveParameters[4].nData := 49; // Configure Control word bit 1 as &#34;Release Holding Brake&#34;
```

## Use of methods
These methods should only be called by an EM.
Base class methods (m_Main) are available at [Base](4_Control_Modules-Base-GBL).

### m_Main
Usually this method does _NOT_ needs to be called. This method is called when the CM is called. See [FB_Base (FB)](5_Auxiliary-Base-FB_Base-\(FB\-GBL)) for more information.

### m_StartFwd
Use this method to start the motor at a specific velocity in forward direction. This can be done, for example, in a sequencer.
```Pascal
//Start the ventilator motor in forward direction, when belt motor is started =&gt; go to the next step
E_MOD_LogicExample1_Seq_AutoExecute.Step1:
	IF s_cmVentilator.m_StartFwd(i_fCfgVelocity := 1375.0) THEN
		s_fbSeqControl.m_ReqStep(E_MOD_LogicExample1_Seq_AutoExecute.Step2);
	END_IF
```

### m_StartRev
Use this method to start the motor at a specific velocity in reverse direction. This can be done, for example, in a sequencer.
```Pascal
//Start the ventilator motor in reverse direction, when belt motor is started =&gt; go to the next step
E_MOD_LogicExample1_Seq_AutoExecute.Step2:
	IF s_cmVentilator.m_StartRev(i_fCfgVelocity := 1375.0) THEN
		s_fbSeqControl.m_ReqStep(E_MOD_LogicExample1_Seq_AutoExecute.Step3);
	END_IF
```

### m_StatisticsReset
When this method is called, then all statistics of this CM are set to zero. For example by command from HMI.
```Pascal
// HMI commands to reset the statistics of the ventilator motor
IF s_bCmdHmiBelt_StatisticsReset THEN
	IF s_cmVentilator.m_StatisticsReset() THEN
		s_bCmdHmiBelt_StatisticsReset := FALSE;
	END_IF
END_IF
```

### m_Stop
Use this method to stop the motor. This can be done, for example, in a sequencer.
```Pascal
//Stop the ventilator motor, when belt motor is stopped =&gt; go to the next step
E_MOD_LogicExample1_Seq_AutoExecute.Step3:
	IF s_cmVentilator.m_Stop(i_bCfgQuickStop := FALSE) THEN
		s_fbSeqControl.m_ReqStep(E_MOD_LogicExample1_Seq_AutoExecute.Step4);
	END_IF
```
Example when stopping the motor for safety reasons.
```Pascal
//Stop the ventilator motor quickly, when belt motor is stopped =&gt; go to the next step
E_MOD_LogicExample1_Seq_AutoExecute.Step3:
	IF s_cmVentilator.m_Stop(i_bCfgQuickStop := TRUE) THEN
		s_fbSeqControl.m_ReqStep(E_MOD_LogicExample1_Seq_AutoExecute.Step4);
	END_IF
```

### m_WriteParameters
Use this method to write only all the motor parameters to the drive.
Motor parameters: 
- fRatedPower		: [kW] Rated power, min 0.0, max 655.35 
- fRatedSpeed		: [RPM] Rated motor speed (without gearbox), min 50, 50000
- fRatedVoltage		: [V] Rated voltage, min 0, max 6535
- fCosinePhi		: Cosine phi, min 0, max 1
- fMaxSpeed		: [RPM] Maximum motor speed (without gearbox), min 0, max 480000
- fRatedCurrent		: [A] Rated current, min 0.001, max 500
- fRatedFrequency	: [Hz] Rated frequency, min 1, max 1000

```Pascal
//Write only the motor parameters to the drive, when all motor parameters are written =&gt; go to the next step
E_MOD_LogicExample1_Seq_AutoExecute.Step3:
	IF s_cmVentilator.m_WriteParameters THEN
		s_fbSeqControl.m_ReqStep(E_MOD_LogicExample1_Seq_AutoExecute.Step4);
	END_IF
```

### m_ReadParameters
Use this method to read only all the motor parameters from the drive.
Available motor parameters: See method m_WriteParameters

```Pascal
//Read only the motor parameters from the drive, when all motor parameters have been read =&gt; go to the next step
E_MOD_LogicExample1_Seq_AutoExecute.Step3:
	IF s_cmVentilator.m_ReadParameters THEN
		IF s_stConfig.stCmVentilator.astMotorParameter[8].fDrivePar &gt; 25.0 THEN // DrivePar is actual value from VFD
			s_fbSeqControl.m_ReqStep(E_MOD_LogicExample1_Seq_AutoExecute.Step4);
		ELSE
			s_fbSeqControl.m_ReqStep(E_MOD_LogicExample1_Seq_AutoExecute.Step5);
		END_IF
	END_IF
```

___
# How to add extra motor parameters
- Increase the GBL library parameter Param_Machine.c_CmMotorVfdLenzeI5xx_NrOfMotorParams. This sets the size of the motor parameter array. See [How to change the value of constants in a library (parameter list)](How-to-change-the-value-of-constants-in-a-library-\(parameter-list\)) for more information on library parameters.
- Before the motor function is being called, set the new array entry of the config struct _astMotorParameter[x]_. 
For example:
```Pascal
// fDrivePar is actual readed value from VFD, so do not write this value
s_stConfig.stCmVentilator.astMotorParameter[7].sName := &#39;Acceleration[s]&#39;;
s_stConfig.stCmVentilator.astMotorParameter[7].fMinValue := 0.0;
s_stConfig.stCmVentilator.astMotorParameter[7].fMaxValue := 100.0;
s_stConfig.stCmVentilator.astMotorParameter[7].fLocalPar := 6.3; // Wanted value
s_stConfig.stCmVentilator.astMotorParameter[7].stCoE_Sdo.nCode := 16#2917;
s_stConfig.stCmVentilator.astMotorParameter[7].stCoE_Sdo.nSubcode := 8;
s_stConfig.stCmVentilator.astMotorParameter[7].stCoE_Sdo.nSize := 2;
s_stConfig.stCmVentilator.astMotorParameter[7].nScalingFactor := 10;
```

___
# How to add extra drive parameters
- Increase the GBL library parameter Param_Machine.c_CmMotorVfdLenzeI5xx_NrOfDriveParams. This sets the size of the motor parameter array. See [How to change the value of constants in a library (parameter list)](How-to-change-the-value-of-constants-in-a-library-\(parameter-list\)) for more information on library parameters.
- Before the motor function is being called, set the new array entry of the config struct astDriveParameters[x]_. 
For example:
```Pascal
s_stConfig.stCmVentilator.astDriveParameters[8].stCoE_Sdo.nCode := 16#2917;
s_stConfig.stCmVentilator.astDriveParameters[8].stCoE_Sdo.nSubcode := 8;
s_stConfig.stCmVentilator.astDriveParameters[8].stCoE_Sdo.nSize := 2;
s_stConfig.stCmVentilator.astDriveParameters[8].stCoE_Sdo.nData := 1; // Parameter value
```### Function Blocks
- [CM_MotorVFD_Lenze_i5xx](CM_MotorVFD_Lenze_i5xx-(POU)-GBL)

### Subfolders
- [4 Control Modules-GBL / Motor-GBL / CM MotorVFD-GBL / CM MotorVFD Lenze i5xx-GBL / DUTs (GBL)](4_Control_Modules-Motor-CM_MotorVFD-CM_MotorVFD_Lenze_i5xx-_DUTs-GBL)

