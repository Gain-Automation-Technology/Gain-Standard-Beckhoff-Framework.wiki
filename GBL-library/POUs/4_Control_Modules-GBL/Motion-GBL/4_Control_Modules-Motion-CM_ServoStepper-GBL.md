
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# 4 Control Modules-GBL / Motion-GBL / CM Servo Stepper-GBL (GBL)

## Implementation
📖 **Related POU:** [CM_ServoStepper](CM_ServoStepper-(POU)-GBL)
# Introduction #
The Servo stepper motor are mainly used to control stepper motors which are controlled by an EL7047 (with or without encoder).

# Hardware #
Set in MOTION -> NC-Task 1 SAF -> Axes -> Your axis -> Drive, Settings Tab, Axis type => Stepper drive (MDP 703).
If the motor has no encoder then set in MOTION -> NC-Task 1 SAF -> Axes -> Your axis -> Enc, NC-Encoder Tab, type => Simulation encoder

Link the axis to the hardware and to the software at MOTION -> NC-Task 1 SAF -> Axes -> Your axis, Settings Tab, Link to IO (Select the desired hardware from the popup) and Link to PLC (Select the desired axes from the popup).

# Testing without motor
Set in MOTION -> NC-Task 1 SAF -> Axes -> Your axis -> Drive, Settings Tab, Axis type => Standard (Mapping via encoder and drive)

# How to implement this function #
See [CM_Servo_Base](4_Control_Modules-CM_Servo-CM_Servo_Base-GBL) for information.### Function Blocks
- [CM_ServoStepper](CM_ServoStepper-(POU)-GBL)

### Subfolders
- [4 Control Modules-GBL / Motion-GBL / CM ServoStepper-GBL / Alarms (GBL)](4_Control_Modules-Motion-CM_ServoStepper-_Alarms-GBL)

- [4 Control Modules-GBL / Motion-GBL / CM ServoStepper-GBL / Config (GBL)](4_Control_Modules-Motion-CM_ServoStepper-_Config-GBL)

- [4 Control Modules-GBL / Motion-GBL / CM ServoStepper-GBL / Hardware (GBL)](4_Control_Modules-Motion-CM_ServoStepper-_Hardware-GBL)

