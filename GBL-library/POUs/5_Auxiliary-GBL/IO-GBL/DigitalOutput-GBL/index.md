
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# 5 Auxiliary-GBL / IO-GBL / Digital Output-GBL (GBL)

## Implementation
📖 **Related POU:** [FB_DigitalOutput](FB_DigitalOutput-(POU)-GBL)
___
# Introduction
The digital output is used to manipulate, for example to delay, the value to hardware.
When simulation is on, then the value is NOT updated (frozen) to the hardware.
The value written to the hardware can be forced to a specific value.
___
# When to use this function
Use this function when a digital value to hardware is used.
___
# Hardware
This function is connected to hardware by the following IO:
| Name | Type | Description | Optional |
|:------------|:-----------:|:----------|:----------:|
| Q_bOut| HW output Boolean | A value to hardware. | Yes |

___
# How to implement this function
## Declaration and Call
Declare this function, generally in a CM.
For example
```Pascal
VAR
	// IO var
	s_fbDoMachineX_Start: FB_DigitalOutput; // Output control machine X start
END_VAR
```
This function should be called in the method _m_Outputs.
For example
```Pascal
// Simulation
IF i_bReqSimulationOn THEN  // Simulation is on
	s_fbDoMachineX_Start.m_SimulationOn();
ELSIF s_bOsrSimulationOff THEN // Simulation is turned off
	s_fbDoMachineX_Start.m_SimulationOff();
END_IF

// Hardware digital outputs
s_fbDoMachineX_Start(
	i_stConfig := i_stConfig.stStart,
	i_bReqOutput := s_tonOutputStartDelay.Q);
```
_i_stConfig_ is the link to the configuration data of this digital output. This data is declared in the configuration struct of the parent.

## Use of methods
These methods should only be called by its parent, normally a CM.
### m_Main
Writting the requested value to the hardware.
Base class methods (m_Main) are available at [Base](4_Control_Modules-Base-GBL).

### m_ForceOn
The value written to the hardware is forced to input value of this method.
Example of method implementation:
```Pascal
// IO test
IF s_bStaStateOfSomething3 THEN
	s_fbDoMachineX_Start.m_ForceOn(i_bValue := TRUE);
ELSE
	s_fbDoMachineX_Start.m_ForceOff();
END_IF
```

### m_ForceOff
Turns off forcing of the hardware value. Example of method implementation is available at [m_ForceOn](#m_forceon).

### m_Simulation_On
The output value to the hardware is 'frozen'.
Example of method implementation:
```Pascal
// Simulation
IF i_bReqSimulationOn THEN  // Simulation is on
	s_fbDoMachineX_Start.m_SimulationOn();
ELSIF s_bOsrSimulationOff THEN // Simulation is turned off
	s_fbDoMachineX_Start.m_SimulationOff();
END_IF
```

### m_Simulation_Off
Turn off simulation. Example of method implementation is available at [m_Simulation_On](#m_Simulation_On).### Function Blocks
- [FB_DigitalOutput](FB_DigitalOutput-(POU)-GBL)

### Subfolders
- [5 Auxiliary-GBL / IO-GBL / DigitalOutput-GBL / Config (GBL)](5_Auxiliary-IO-DigitalOutput-_Config-GBL)

