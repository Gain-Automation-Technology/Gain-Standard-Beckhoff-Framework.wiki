
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# 4 Control Modules-GBL / Base-GBL (GBL)

## Implementation
📖 **Related POU:** [FB_CM_Base](FB_CM_Base-(POU)-GBL)
___
# Introduction #

This function is used as base class for all Control Modules. It provides standard functionality which is needed for any CM, such as:
- FB_Base [More info](5_Auxiliary-Base-GBL)
- Alarm collector [More info](1_Management_Layer-AlarmManagement-AlarmCollector-GBL)
  - Interfacing to the parent alarm collector
  - Interfacing to alarm handlers
  - Interfacing to HMI EM-function block
- Standard methods
- Simulation variables _s_bStaSimulationOn_ and _s_bOsrSimulationOff_
- Variable to reset alarms _s_bReqResetAlarms_
___
# When to use this function
Use this function when creating a new CM.
___
# How to implement this function #
When creating an CM then extends this new CM with FB_CM_Base
For example
```Pascal
FUNCTION_BLOCK FB_CM_Ionizer EXTENDS FB_CM_Base
```

## Use of methods ##
These methods should only be called by an EM.

### m_Main ###
Usually this method does _NOT_ needs to be called. This method is called when the CM is called (and once is often enough). 
___
# Block IO #
## Inputs ##
_i_bReqEnable_ is intended to enable the alarms and allow the CM to be controlled by the methods. When inactive the CM will stop and all alarms will be disabled and turned off.  Usually is the EMs _s_bStaEnable_ sufficient. When the CM is not allowed to alarm and run, while the EM is enabled, then add another variable. For example:
```Pascal
i_bReqEnable := s_bStaEnable AND NOT s_bCmdSpecificCmDisabled, 
```
_i_bReqReset_ is used as a request to reset all alarms, if the alarming condition is inactive, via _s_bReqResetAlarms_ at __m_Logic_.
_i_bAlwManualCtrl_ allows to enable the HMI buttons/functionality. Usually these buttons are to be enabled only when in manual mode. (See [How to build an Equipment Module](How-to-build-an-Equipment-Module) for more info.)
_i_bReqSimulationOn_ is used as a request to enable simulation for the CM. When this is enabled then no hardware outputs are written, no hardware inouts are read. The CM will response in a &#39;happy flow&#39; to the commands. Standard the _GVL_GBL.g_bSimulationOn_ can be linked here.
_i_itfAlarmCollector_Parent_ is the interface to the alarm collector of the EM. This to allow alarm actions take place on the EM.

## Outputs ##
_q_bStaEnabled_ is to indicate that the module is enabled.
_q_stStaAlarms_CollectedAction_ is the collected state of alarm handlers and child alarm collectors### Function Blocks
- [FB_CM_Base](FB_CM_Base-(POU)-GBL)

### Subfolders
- [4 Control Modules-GBL / Base-GBL / Config (GBL)](4_Control_Modules-Base-_Config-GBL)

- [4 Control Modules-GBL / Base-GBL / Statistics (GBL)](4_Control_Modules-Base-_Statistics-GBL)

