
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# 2 Units-GBL / Base-GBL (GBL)

## Implementation
📖 **Related POU:** [FB_UN_Base](FB_UN_Base-(POU)-GBL)
___
# Introduction
This function is used as base class for all Units. It provides standard functionality which is needed for any unit, such as:
- FB_Base [More info](5_Auxiliary-Base-GBL)
- PackML [More info](5_Auxiliary-PackML-GBL)
  - PackML state-methods
  - Interfacing to the ModeManager to recieve commands
- Alarm collector [More info](1_Management_Layer-AlarmManagement-AlarmCollector-GBL)
  - Interfacing to alarm handlers
  - Interfacing to HMI unit-function block
- Standard methods
___
# When to use this function
Use this function when creating a new unit.
___
# How to implement this function
When creating an unit then extends this new unit with FB_UN_Base
For example
```Pascal
FUNCTION_BLOCK FB_UN_Infeed EXTENDS FB_UN_Base
```

## Implementation examples
### Status enabled
Example usage of the _s_bStaEnable_, which is set by __i_bReqEnable__. These statements should be located at __m_Logic_.
```Pascal
// Allow alarming when module is enabled
s_bReqAlarmCollector_Enable := s_bStaEnable;

// Allow PackML when module is enabled. 
s_fbPackML.bCfgEnabled := s_bStaEnable;
```

### Allow manual control from HMI
Example usage of the _s_bAlwManualControl_, which is used at the HMI funcions to allow state changes of buttons and other controls. These statements should be located at __m_Logic_.
```Pascal
// Allow manual control from HMI when the actual mode is &#39;Manual&#39; and actual state is &#39;Execute&#39;
s_bAlwManualControl := s_fbPackML.p_eActMode = E_PackML_Mode.Manual AND s_fbPackML.p_eActState = E_PackML_State.Execute;
```
___
# Block IO
## Inputs
_i_bReqEnable_ is intended as a request to enable the module. In the base is nothing controlled by this signal.
_i_bReqReset_ is used as a request to reset all alarms. 
_i_bReqSimulationOn_ is the request to turn on/off simulation.
_i_itfAlarmManager_ is the connection to the Alarm manager.
_i_stPackML_Command_  is the communication with the ModeManager to recieve PackML commands.
_i_itfPackML_StatusManager_ is the communication with the PackML status manager.

## Outputs
_q_bStaEnabled_ is to indicate that the unit is enabled.
_q_stStaAlarms_CollectedAction_ is the collected state of alarm handlers and child alarm collectors.
_q_stStaPackML_ indicates the actual PackML status of the unit.### Function Blocks
- [FB_UN_Base](FB_UN_Base-(POU)-GBL)

