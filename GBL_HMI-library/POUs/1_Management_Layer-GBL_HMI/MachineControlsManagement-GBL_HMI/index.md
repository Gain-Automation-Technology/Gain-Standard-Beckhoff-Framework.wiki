
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL_HMI Library</a>
</div>

# 1 Management Layer-GBL HMI / Machine Controls Management-GBL HMI (GBL_HMI)

## Implementation
📖 **Related POU:** [FB_HMI_MachineControlsManager_StartStopMode](FB_HMI_MachineControlsManager_StartStopMode-(POU)-GBL_HMI)
___
# Introduction #
The HMI Machine Controls Manager (2 Button Control) is used to show the controls of a [MachineControlsManagement](1_Management_Layer-ModeManagement-GBL) on a HMI, when the configured control type is &#39;StartBtnAndStopBtn&#39; (2 control buttons). This function is _NOT_ an &#39;AddOn&#39; and therefor must _NOT_ be linked by an interface to the &#39;main&#39; function.
___
# Hardware #
This function is part of the Gain HMI. In order for the HMI to show this function correctly, it must be able to connect to the symbols in the following HMI functions:
- [FB_HmiButton (FB)](5_Auxiliary-HMI-FB_HmiButton-\(FB\-GBL%2DHMI))
___
# How to implement this function #
The HMI controls goes to the main function simply by block outputs.
## Declaration and Call ##
Declare this function in the global variable list, where also the units and other managers are declared.
Declaration example:
```Pascal	
// Management
	g_fbHmiMachCtrlsManager : FB_HMI_MachineControlsManager_2BtnCtrl;
```

This function should be called in the Area in the method _m_Main, where also the units and other managers are called. The _i_itfModule_ must not be linked to the main function!
The outputs of this block should be connect to [ModeManagement](1_Management_Layer-ModeManagement-GBL).
Call example:
```Pascal
// Management
	// Machine Controls manager - HMI
	GVL_Area100.g_fbHmiMachCtrlsManager(
		i_itfModule	:= , 
		q_bReqStart	=&gt; , 
		q_bReqStop	=&gt; , 
		q_eReqMode	=&gt; );

```

## Use of methods ##
None of the methods should be called outside this function.### Function Blocks
- [FB_HMI_MachineControlsManager_StartStopMode](FB_HMI_MachineControlsManager_StartStopMode-(POU)-GBL_HMI)

