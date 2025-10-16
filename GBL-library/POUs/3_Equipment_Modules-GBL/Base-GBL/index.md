
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# 3 Equipment Modules-GBL / Base-GBL (GBL)

## Implementation
📖 **Related POU:** [FB_EM_Base](FB_EM_Base-(POU)-GBL)
___
# Introduction
This function is used as base class for all Equipment Modules. It provides standard functionality which is needed for any EM, such as:
- FB_Base [More info](5_Auxiliary-Base-GBL)
- PackML [More info](5_Auxiliary-PackML-GBL)
  - PackML state-methods
  - Interfacing to the PackML tree
- Alarm collector [More info](1_Management_Layer-AlarmManagement-AlarmCollector-GBL)
  - Interfacing to the parent alarm collector
  - Interfacing to alarm handlers
  - Interfacing to HMI EM-function block
- Standard methods
___
# When to use this function
Use this function when creating a new EM.
___
# How to implement this function
When creating an EM then extends this new EM with FB_EM_Base
For example
```Pascal
FUNCTION_BLOCK FB_EM_ConveyorGroup EXTENDS FB_EM_Base
```

More info about EM building: [How to build an Equipment Module](How-to-build-an-Equipment-Module)

## Implementation examples
### Status enabled
Example usage of the _s_bStaEnable_, which is set by __i_bReqEnable__. These statements should be located at __m_Logic_.
```Pascal
// Allow alarming when module is enabled
s_bReqAlarmCollector_Enable := s_bStaEnable;

// Allow PackML when module is enabled. 
s_stPML.stConfig.bEnabled := s_bStaEnable;
```

### Allow manual control from HMI
Example usage of the _s_bAlwManualControl_, which is used at the HMI funcions to allow state changes of buttons and other controls. These statements should be located at __m_Logic_.
```Pascal
// Allow manual control from HMI when the actual mode is &#39;Manual&#39; and actual state is &#39;Execute&#39;
s_bAlwManualControl := s_stPML.stStatus.eActMode = E_PackML_Mode.Manual AND s_stPML.stStatus.eActState = E_PackML_State.Execute;
```
___
# Block IO
## Inputs
_i_bReqEnable_ is intended as a request to enable the module. In the base is nothing controlled by this signal.
_i_bReqReset_ is used as a request to reset all alarms, if the alarming condition is inactive.
_i_bStaSafetyOk_ is intended to indicate that the safety for this EM is in the healthy state. In the base is nothing controlled by this signal.
_i_bReqSimulationOn_ is the request to turn on/off simulation.
_i_itfPackML_Parent_  is the interface to the parent PackML.
_i_itfAlarmCollector_Parent_ is the interface to the parent alarm collector.

## Outputs
_q_bStaEnabled_ is to indicate that the module is enabled.
_q_stStaAlarms_CollectedAction_ is the collected state of alarm handlers and child alarm collectors.
_q_stStaPackML_ indicates the actual PackML status of the Equipment Module.### Function Blocks
- [FB_EM_Base](FB_EM_Base-(POU)-GBL)

