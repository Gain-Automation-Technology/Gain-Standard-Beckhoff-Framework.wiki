
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# 5 Auxiliary-GBL / IO-GBL / Light-GBL (GBL)

## Implementation
📖 **Related POU:** [FB_Light](FB_Light-(POU)-GBL)
___
# Introduction
The light function is used to control a light by a digital output. The light can be turned on continuously or blinking on a pre-set time interval.
Basically it is a [FB_DigitalOutput](5_Auxiliary-IO-DigitalOutput-GBL) with the option to flash, set by a time interval.
___
# When to use this function
Use this function when to control a hardware-light (or blinking signal) is needed.
___
# Hardware
This function is connected to hardware by the following IO:
| Name | Type | Description | Optional |
|:------------|:-----------:|:----------|:----------:|
| Light| Digital Output | Signal to the hardware light. | Yes |

___
# How to implement this function
## Declaration and Call
Declare this function, generally in a CM.
For example
```Pascal
VAR
	// IO var
	s_fbRedLight	: FB_Light;
END_VAR
```
This function should be called in the method _m_Outputs.
For example
```Pascal
// Hardware digital outputs
// Red light	
s_fbRedLight(
	i_bReqLightOn		:= s_bStaStateOfSomething, // Turns light on continuously
	i_bReqFlashLight	:= s_bStaStateOfSomething2, // Turns light on flashing (interval set in the config struct)
	i_stConfig		:= s_stConfig.stRedLight);	
```
_i_stConfig_ is the link to the configuration data of this light. This data is declared in the configuration struct of the parent.

## Use of methods
There are no methods which should be called outside the function itself.### Function Blocks
- [FB_Light](FB_Light-(POU)-GBL)

### Subfolders
- [5 Auxiliary-GBL / IO-GBL / Light-GBL / Config (GBL)](5_Auxiliary-IO-Light-_Config-GBL)

