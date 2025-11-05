
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# 5 Auxiliary-GBL / IO-GBL / Digital Input-GBL (GBL)

## Implementation
📖 **Related POU:** [FB_DigitalInput](FB_DigitalInput-(POU)-GBL)
___
# Introduction
The digital input is used to manipulate, for example to delay, the value from hardware.
___
# When to use this function
Use this function when a digital value from hardware is used.
___
# Hardware
This function is connected to hardware by the following IO:
| Name | Type | Description | Optional |
|:------------|:-----------:|:----------|:----------:|
| I_bIn | HW input Boolean | The actual value from hardware. | Yes |

___
# How to implement this function
## Declaration and Call
Declare this function, generally in a CM.
For example
```Pascal
VAR
	// IO var
	s_fbFbForward : FB_DigitalInput; // Input feedback direction motor forward
END_VAR
```
This function should be called in the method _m_Inputs.
For example
```Pascal
// Simulation
IF i_bReqSimulationOn THEN // Simulation is on
	s_fbFbForward.m_SimulationOn(i_bValue := s_fbForward.q_bStaOutput);
ELSIF s_bOsrSimulationOff THEN // Simulation is turned off
	s_fbFbForward.m_SimulationOff();
END_IF

// Hardware digital inputs
s_fbFbForward(i_stConfig := i_stConfig.stFbForward);
```
_i_stConfig_ is the link to the configuration data of this digital input. This data is declared in the configuration struct of the parent.

## Use of methods
These methods should only be called by its parent, normally a CM.
### m_Main
Base class methods (m_Main) are available at [Base](4_Control_Modules-Base-GBL).

### m_Filter
Filtering the hardware value to the filtered value. By default is [On/Off delay](5_Auxiliary-Filters-FB_FilterOnOffDelay-\(FB\-GBL)) filter applied.

It is possible to apply a specific filter by inheriting the FB_DigitalInput function and overwriting the m_Filter method. See [Filters](5_Auxiliary-Filters-GBL) for default available filters. Make sure that the m_Filter method contains at least the following declarations:
```Pascal
METHOD PUBLIC m_Filter : BOOL // Filtered value used at q_bStaValue and p_bStaValue
VAR_INPUT
	i_bValue : BOOL;
END_VAR
```

### m_Simulation_On
To set the simulated value as q_bStaValue and p_bStaValue.
Example of method implementation:
```Pascal
// Simulation
IF i_bReqSimulationOn THEN // Simulation is on
	s_fbFbForward.m_SimulationOn(i_bValue := s_fbForward.q_bStaOutput);
ELSIF s_bOsrSimulationOff THEN // Simulation is turned off
	s_fbFbForward.m_SimulationOff();
END_IF
```

### m_Simulation_Off
Turn off simulation. Example of method implementation is available at [m_Simulation_On](#m_Simulation_On).### Function Blocks
- [FB_DigitalInput](FB_DigitalInput-(POU)-GBL)

### Subfolders
- [5 Auxiliary-GBL / IO-GBL / DigitalInput-GBL / Config (GBL)](5_Auxiliary-IO-DigitalInput-_Config-GBL)

