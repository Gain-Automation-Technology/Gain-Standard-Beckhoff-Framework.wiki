
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# 5 Auxiliary-GBL / IO-GBL / Analog Output-GBL (GBL)

## Implementation
📖 **Related POU:** [FB_AnalogOutput](FB_AnalogOutput-(POU)-GBL)
___
# Introduction
The analog output is used to manipulate, for example to scale, a value to hardware.
When simulation is on, then the value is NOT updated (frozen) to the hardware.
The value written to the hardware can be forced to a specific value.
___
# When to use this function
Use this function when an analog value to hardware is used.
___
# Hardware
This function is connected to hardware by the following IO:
| Name | Type | Description | Optional |
|:------------|:-----------:|:----------|:----------:|
| Q_nStaValue| HW output integer | A value to hardware. | Yes |

___
# How to implement this function
## Declaration and Call
Declare this function, generally in a CM.
For example
```Pascal
VAR
	// IO var
	s_fbAoMachineX_Speed : FB_AnalogOutput;
END_VAR
```
This function should be called in the method _m_Outputs.
For example
```Pascal
// Simulation
IF i_bReqSimulationOn THEN  // Simulation is on
	s_fbAoMachineX_Speed.m_SimulationOn();
ELSIF s_bOsrSimulationOff THEN // Simulation is turned off
	s_fbAoMachineX_Speed.m_SimulationOff();
END_IF

// Hardware analog outputs
// Machine X: Speed signal
s_fbAoMachineX_Speed(
	//i_fValue	:= ,// Set at sequencers 
	i_stConfig	:= s_stConfig.stAoMachineX_Speed);
```
_i_stConfig_ is the link to the configuration data of this analog output. This data is declared in the configuration struct of the parent.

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
	s_fbAoMachineX_Speed.m_ForceOn(i_fValue := 123.4);
ELSE
	s_fbAoMachineX_Speed.m_ForceOff();
END_IF
```

### m_ForceOff
Turns off forcing of the hardware value. Example of method implementation is available at [m_ForceOn](#m_forceon).

### m_Simulation_On
The output value to the hardware is &#39;frozen&#39;.
Example of method implementation:
```Pascal
// Simulation
IF i_bReqSimulationOn THEN  // Simulation is on
	s_fbAoMachineX_Speed.m_SimulationOn();
ELSIF s_bOsrSimulationOff THEN // Simulation is turned off
	s_fbAoMachineX_Speed.m_SimulationOff();
END_IF
```

### m_Simulation_Off
Turn off simulation. Example of method implementation is available at [m_Simulation_On](#m_Simulation_On).### Function Blocks
- [FB_AnalogOutput](FB_AnalogOutput-(POU)-GBL)

### Subfolders
- [5 Auxiliary-GBL / IO-GBL / AnalogOutput-GBL / Config (GBL)](5_Auxiliary-IO-AnalogOutput-_Config-GBL)

