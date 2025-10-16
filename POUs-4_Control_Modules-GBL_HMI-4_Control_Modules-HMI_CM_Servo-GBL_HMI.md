
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL_HMI Library</a>
</div>

# 4 Control Modules-GBL HMI / HMI CM Servo-GBL HMI (GBL_HMI)

## Implementation
📖 **Related POU:** [HMI_CM_ServoAX8000](HMI_CM_ServoAX8000-(POU)-GBL_HMI)
___
# Introduction #
The HMI servo is used to show the controls, status and alarms of a [CM_Servo](4_Control_Modules-CM_Servo-GBL) on a HMI. This function is an &#39;AddOn&#39; and therefor must be linked by an interface to the &#39;main&#39; function.
___
# Hardware #
This function is part of the Gain HMI. In order for the HMI to show this CM correctly, it must be able to connect to the symbols in the following HMI functions:
- [FB_HmiButton (FB)](5_Auxiliary-HMI-FB_HmiButton-\(FB\-GBL%2DHMI))
- [FB_HmiLed (FB)](5_Auxiliary-HMI-FB_HmiLed-\(FB\-GBL%2DHMI))
- [GVL_GBL_AlarmHmi (GVL)](GVL_GBL_AlarmHmi-\(GVL\-GBL%2DHMI))
- [ST_HMI_CM_Servo_Parameters (STRUCT)](4_Control_Modules-HMI_CM_Servo-DUT-ST_HMI_CM_Servo_Parameters-\(STRUCT\-GBL%2DHMI)); To show the parameters Requested position and requested offset.
- [ST_HMI_CM_Servo_Values (STRUCT)](4_Control_Modules-HMI_CM_Servo-DUT-ST_HMI_CM_Servo_Values-\(STRUCT\-GBL%2DHMI)); To show the actual position
___
# How to implement this function #
This function uses the interface [ITF_CM_ServoBase (ITF)](4_Control_Modules-CM_Servo-CM_Servo_Base-DUTs-ITF_CM_ServoBase-\(ITF\-GBL)) from the [CM_Servo](4_Control_Modules-CM_Servo-GBL). So make sure this interface is available, for more information read [How to build a HMI Equipment module](How-to-build-a-HMI-Equipment-module).
## Declaration and Call ##
Declare this function in an HMI-EM (See [How to build a HMI Equipment module](How-to-build-a-HMI-Equipment-module) for more info.)
This function should be called in the HMI-EM in the method _m_Main.
Declaration example:
```Pascal
// Hmi Control Modules 
	s_hmiCmAxis1 : HMI_CM_Servo_Gain;
```

Call example:
```Pascal
// Axis 1
s_hmiCmAxis1(
	i_itfModule		:= s_itfEmLogicExample1.p_itfCmAxis1, 
	i_eCfgMoveAbs	:= E_HMI_CM_SERVO_MoveAbsMode_Direction.MoveToModuloPosShortestWay);
```

## Use of methods ##
Methods of this function are being called by the [CM_Servo](4_Control_Modules-CM_Servo-GBL).### Function Blocks
- [HMI_CM_ServoAX8000](HMI_CM_ServoAX8000-(POU)-GBL_HMI)

