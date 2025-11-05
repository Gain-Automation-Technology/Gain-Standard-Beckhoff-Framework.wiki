
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# 5 Auxiliary-GBL / IO-GBL / Push Button Light-GBL (GBL)

## Implementation
📖 **Related POU:** [FB_PushButtonLight](FB_PushButtonLight-(POU)-GBL)
___
# Introduction
The PushButtonlight function is used to control a light by a light function and the button input by digital input function. The light can be turned on continuously or blinking on a pre-set time interval. The button input is NOT automatically connected with light in any way.
Basically it is a [FB_Light](5_Auxiliary-IO-Light-GBL) with a [FB_DigitalInput](5_Auxiliary-IO-DigitalInput-GBL).
___
# When to use this function
Use this function when to control a hardware-light (or blinking signal) is needed.
___
# Hardware
This function is connected to hardware by the following IO:
| Name | Type | Description | Optional |
|:------------|:-----------:|:----------|:----------:|
| Push button| Digital Input | Signal from the hardware button. | Yes |
| Light| Digital Output | Signal to the hardware light. | Yes |

___
# How to implement this function
## Declaration and Call
Declare this function, generally in a CM.
For example
```Pascal
VAR
	// IO var
	s_fbBlueButton	: FB_PushButtonLight;
END_VAR
```
This function should be called in the method _m_Inputs. It should be called at the inputs because the button functionality is more important than the light functionality.
For example
```Pascal
// Hardware digital inputs
// Blue button with light
s_fbBlueButton(
	i_bReqLightOn		:= s_fbBlueButton.q_bStaInput, // Turns light on continuously
	i_bReqFlashLight	:= s_bStaStateOfSomething, / Turns light on flashing (interval set in the config struct)
	i_stConfig		:= s_stConfig.stBlueButton);
```
_i_stConfig_ is the link to the configuration data of this push-button-light. This data is declared in the configuration struct of the parent.

## Use of methods
There are no methods which should be called outside the function itself.### Function Blocks
- [FB_PushButtonLight](FB_PushButtonLight-(POU)-GBL)

### Subfolders
- [5 Auxiliary-GBL / IO-GBL / PushButtonLight-GBL / Config (GBL)](5_Auxiliary-IO-PushButtonLight-_Config-GBL)

