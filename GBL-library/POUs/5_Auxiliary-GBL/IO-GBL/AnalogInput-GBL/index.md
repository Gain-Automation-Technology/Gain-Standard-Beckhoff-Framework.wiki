
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# 5 Auxiliary-GBL / IO-GBL / Analog Input-GBL (GBL)

## Implementation
📖 **Related POU:** [FB_AnalogInput](FB_AnalogInput-(POU)-GBL)
___
# Introduction
The analog input is used to manipulate, for example to scale, the value from hardware.
___
# When to use this function
Use this function when a value from hardware is used.
___
# Hardware
This function is connected to hardware by the following IO:
| Name | Type | Description | Optional |
|:------------|:-----------:|:----------|:----------:|
| I_nActValue | HW input integer | The actual value from hardware. | Yes |
| I_bStaOverrange | HW input boolean | Signal to indicate that the measured voltage, current, resistance is higher then the accepted range. | Yes |
| I_bStaUnderrange | HW input boolean  | Signal to indicate that the measured voltage, current, resistance is lower then the accepted range. | Yes |
| I_bStaError | HW input boolean  | Signal to indicate short circuit or wire break. Check the terminal documentation for more information about it | Yes |
___
# How to implement this function
## Declaration and Call
Declare this function, generally in a CM.
For example
```Pascal
VAR
	// IO var
	s_fbActPosition : FB_AnalogInput;  // Feedback motor thermisch ok
END_VAR
```
This function should be called in the method _m_Inputs.
For example
```Pascal
// Simulation
IF i_bReqSimulationOn THEN // Simulation is on
	// Calculate simulation value
	s_fSimValActPos := (s_fCmdPosition * 0.001) + (s_fSimValActPos *(1 - 0.001));
	// Analog input simulation on
	s_fbActPosition.m_SimulationOn(i_fValue := s_fSimValActPos);
ELSIF s_bOsrSimulationOff THEN // Simulation is turned off
	// Analog input simulation off
	s_fbActPosition.m_SimulationOff();
END_IF

// Hardware analog inputs
s_fbActPosition(i_stConfig := i_stConfig_AF.stFbPosition);
```
_i_stConfig_ is the link to the configuration data of this analog input. This data is declared in the configuration struct of the parent.

## Use of methods
These methods should only be called by its parent, normally a CM.
### m_Main
Scaling of the raw value to a scaled value.
Base class methods (m_Main) are available at [Base](4_Control_Modules-Base-GBL).

### m_Filter
Filtering the scaled value to the filtered value. By default is [Running average](5_Auxiliary-Filters-FB_FilterRunningAverage-\(FB\-GBL)) filter applied.

It is possible to apply a specific filter by inheriting the FB_AnalogInput function and overwriting the m_Filter method. See [Filters](5_Auxiliary-Filters-GBL) for default available filters. Make sure that the m_Filter method contains at least the following declarations:
```Pascal
METHOD PUBLIC m_Filter : LREAL // Filtered value used at q_fStaValue and p_fStaValue
VAR_INPUT
	i_fValue : LREAL; // Scaled value
END_VAR
```

### m_Simulation_On
To set the simulated value as q_fStaValue and p_fStaValue.
Example of method implementation:
```Pascal
// Simulation
IF i_bReqSimulationOn THEN // Simulation is on
	// Calculate simulation value
	s_fSimValActPos := (s_fCmdPosition * 0.001) + (s_fSimValActPos *(1 - 0.001));

	s_fbActPosition.m_SimulationOn(i_fValue := s_fSimValActPos);
ELSIF s_bOsrSimulationOff THEN // Simulation is turned off
	s_fbActPosition.m_SimulationOff();
END_IF
```

### m_Simulation_Off
Turn off simulation. Example of method implementation is available at [m_Simulation_On](#m_Simulation_On).### Function Blocks
- [FB_AnalogInput](FB_AnalogInput-(POU)-GBL)

### Subfolders
- [5 Auxiliary-GBL / IO-GBL / AnalogInput-GBL / Config (GBL)](5_Auxiliary-IO-AnalogInput-_Config-GBL)

