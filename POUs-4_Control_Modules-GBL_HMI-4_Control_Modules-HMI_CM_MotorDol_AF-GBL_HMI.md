
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL_HMI Library</a>
</div>

# 4 Control Modules-GBL HMI / HMI CM Motor Dol AF-GBL HMI (GBL_HMI)

## Implementation
📖 **Related POU:** [HMI_CM_MotorDol_AF](HMI_CM_MotorDol_AF-(POU)-GBL_HMI)
___
# Introduction #
The HMI motor Direct-OnLine with analog position feedback is used to show the controls, status and alarms of a [CM_MotorDol_AnalogPositionFeedback](4_Control_Modules-CM_MotorDol_AnalogPositionFeedback-GBL) on a HMI. This function is an &#39;AddOn&#39; and therefor must be linked by an interface to the &#39;main&#39; function.
___
# Hardware #
This function is part of the Gain HMI. In order for the HMI to show this CM correctly, it must be able to connect to the symbols in the following HMI functions:
- [FB_HmiButton (FB)](5_Auxiliary-HMI-FB_HmiButton-\(FB\-GBL%2DHMI))
- [FB_HmiLed (FB)](5_Auxiliary-HMI-FB_HmiLed-\(FB\-GBL%2DHMI))
- [GVL_GBL_AlarmHmi (GVL)](GVL_GBL_AlarmHmi-\(GVL\-GBL%2DHMI))
___
# How to implement this function #
This function uses the interface [ITF_CM_MotorDol_AF (ITF)](4_Control_Modules-CM_MotorDol_AnalogPositionFeedback-DUTs-ITF_CM_MotorDol_AF-\(ITF\-GBL)) from the [CM_MotorDol_AnalogPositionFeedback](4_Control_Modules-CM_MotorDol_AnalogPositionFeedback-GBL). So make sure this interface is available, for more information read [How to build a HMI Equipment module](How-to-build-a-HMI-Equipment-module).
## Declaration and Call ##
Declare this function in an HMI-EM (See [How to build a HMI Equipment module](How-to-build-a-HMI-Equipment-module) for more info.)
This function should be called in the HMI-EM in the method _m_Main.
Declaration example:
```Pascal
// Hmi Control Modules 
	s_hmiCmHeightAdjuster : HMI_CM_MotorDol_AF_Gain;
```

Call example:
```Pascal
// Height adjuster motor
	s_hmiCmHeightAdjuster(i_itfModule := s_itfEmLogicExample1.p_itfCmHeightAdjuster);
```

## Use of methods ##
Methods of this function are being called by the [CM_MotorDol_AnalogPositionFeedback](4_Control_Modules-CM_MotorDol_AnalogPositionFeedback-GBL).### Function Blocks
- [HMI_CM_MotorDol_AF](HMI_CM_MotorDol_AF-(POU)-GBL_HMI)

