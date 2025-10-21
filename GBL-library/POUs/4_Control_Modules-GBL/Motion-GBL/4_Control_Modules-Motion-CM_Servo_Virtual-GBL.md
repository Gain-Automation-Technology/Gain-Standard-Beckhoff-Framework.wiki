
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# 4 Control Modules-GBL / Motion-GBL / CM Servo Virtual-GBL (GBL)

## Implementation
📖 **Related POU:** [CM_Servo_Virtual](CM_Servo_Virtual-(POU)-GBL)
# Introduction #
The virtual servo are mainly used to control other servo motors. This motor has no hardware.

# Hardware #
Set in MOTION -&gt; NC-Task 1 SAF -&gt; Axes -&gt; Your axis -&gt; Drive, Settings Tab, Axis type =&gt; Standard (Mapping via encoder and drive).

Link the axis to the hardware and to the software at MOTION -&gt; NC-Task 1 SAF -&gt; Axes -&gt; Your axis, Settings Tab, Link to IO (keep empty) and Link to PLC (Select the desired axes from the popup).

# How to implement this function #
See [CM_Servo_Base](4_Control_Modules-CM_Servo-CM_Servo_Base-GBL) for information.### Function Blocks
- [CM_Servo_Virtual](CM_Servo_Virtual-(POU)-GBL)

### Subfolders
- [4 Control Modules-GBL / Motion-GBL / CM Servo Virtual-GBL / Alarms (GBL)](4_Control_Modules-Motion-CM_Servo_Virtual-_Alarms-GBL)

- [4 Control Modules-GBL / Motion-GBL / CM Servo Virtual-GBL / Config (GBL)](4_Control_Modules-Motion-CM_Servo_Virtual-_Config-GBL)

- [4 Control Modules-GBL / Motion-GBL / CM Servo Virtual-GBL / Hardware (GBL)](4_Control_Modules-Motion-CM_Servo_Virtual-_Hardware-GBL)

