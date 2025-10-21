
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL_XTS Library</a>
</div>

# 4 Control Modules-GBL XTS / CM Servo CA-GBL XTS (GBL_XTS)

## Implementation
📖 **Related POU:** [CM_Servo_CaAddon](CM_Servo_CaAddon-(POU)-GBL_XTS)
___
# Introduction
The CM_Servo_CaAddon is an &#39;AddOn&#39; of the [CM_Servo_Base](4_Control_Modules-Motion-CM_Servo_Base-GBL).

This implementation-documentation is an &#39;AddOn&#39; of the [Motion](4_Control_Modules-Motion-GBL) wiki-page.

Implement this function when collision avoidance functions are needed for a motion axes.

The collision avoidance functionality are put in an &#39;AddOn&#39; to save on license costs.
___
# How to implement this function
## Declaration and Call
Declare this addon-function in an EM below the axis declaration (See [How to build an Equipment Module](How-to-build-an-Equipment-Module) for more info.)
This addon does NOT need to be called. This is handled in the declaration

Declaration example for a servo drive with collision avoidance functionality:
```Pascal
// Control modules
	s_cmAxis1			: CM_ServoEL72XX;
	s_cmAxis1Cam		: CM_Servo_CaAddon(s_cmAxis1);
```

## Use of methods
See [Motion - Use of methods](4_Control_Modules-Motion#Use_of_methods-GBL).### Function Blocks
- [CM_Servo_CaAddon](CM_Servo_CaAddon-(POU)-GBL_XTS)

