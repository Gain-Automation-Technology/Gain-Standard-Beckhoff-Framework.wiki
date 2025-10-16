
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL_FlyingSaw Library</a>
</div>

# 4 Control Modules-GBL FlyingSaw / CM Servo Flying Saw-GBL Flying Saw (GBL_FlyingSaw)

## Implementation
📖 **Related POU:** [CM_Servo_FlyingSawAddon](CM_Servo_FlyingSawAddon-(POU)-GBL_FlyingSaw)
___
# Introduction
The CM_Servo_FlyingSaw is an &#39;AddOn&#39; of the [CM_Servo_Base](4_Control_Modules-Motion-CM_Servo_Base-GBL).

This implementation-documentation is an &#39;AddOn&#39; of the [Motion](4_Control_Modules-Motion-GBL) wiki-page.

Implement this function when flying-saw functions are needed for a motion axes.

The flying-saw functionality are put in an &#39;AddOn&#39; to save on license costs.
___
# How to implement this function
## Declaration and Call
Declare this addon-function in an EM below the axis declaration (See [How to build an Equipment Module](How-to-build-an-Equipment-Module) for more info.)
This addon does NOT need to be called. This is handled in the declaration

Declaration example for a servo drive with camming functionality:
```Pascal
// Control modules
	s_cmAxis1		: CM_ServoEL72XX;
	s_cmAxis1Fly		: CM_Servo_FlyingSawAddon(s_cmAxis1);

	//Another option is:
	s_cmAxis2		: CM_ServoEL72XX;
	s_cmAxis2Fly		: CM_Servo_FlyingSawAddon(0);

	//In _m_Init of the EM:
	s_cmAxis2.m_AddAddOn(s_cmAxis1Fly);


```

## Use of methods
See [Motion - Use of methods](4_Control_Modules-Motion#Use_of_methods-GBL).### Function Blocks
- [CM_Servo_FlyingSawAddon](CM_Servo_FlyingSawAddon-(POU)-GBL_FlyingSaw)

