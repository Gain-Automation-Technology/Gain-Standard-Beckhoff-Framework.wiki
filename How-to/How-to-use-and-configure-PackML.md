<div style="margin-bottom: 12px;">
  <a href="How-to" style="text-decoration:none;">⬅️ Back to How-to Guides</a>
</div>
<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 8px; margin-bottom: 24px; color: white;">
  <h1 style="margin: 0; color: white; font-size: 28px;">📚 use and configure PackML</h1>
  <p style="margin: 8px 0 0 0; opacity: 0.9; font-size: 16px;">Gain Standard Beckhoff Framework - How-to Guide</p>
</div>

<div style="background: #f8f9fa; border-left: 4px solid #28a745; padding: 16px; margin-bottom: 24px;">
  <strong>💡 Quick Navigation</strong><br>
  Use your browser's table of contents (Ctrl+F to search) or the section headers below to quickly jump to specific parts of this guide.
</div>

<div style="max-width: 900px; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; line-height: 1.6;">

___
## Table Of Contents

- [Introduction](#introduction)
- [How to use](#how-to-use)
  - [States](#states)
  - [Modes](#modes)
- [Configuration options](#configuration-options)
  - [c\_nMaxNrOfChildren](#c_nmaxnrofchildren)
  - [c\_nMaxNrOfChildrenPerParent](#c_nmaxnrofchildrenperparent)
  - [c\_nNrOfSubStates\_Starting](#c_nnrofsubstates_starting)
  - [c\_nNrOfSubStates\_Unholding](#c_nnrofsubstates_unholding)
  - [c\_nNrOfSubStates\_Unsuspending](#c_nnrofsubstates_unsuspending)
___
# Introduction
The PackML can be configured to to the projects needs.
___
# How to use
## States
The PackML states model allows you to use different states, such as 'Idle', 'Starting', 'Execute', 'Stopping', etc. At each state a method is called at the units and EMs. So when the current state is 'Starting', then the method m_Starting is being called. When the StateComplete is activated, then the next state can become active. A parent can only go to the next state when all its children have reached or passed that state.

The list of available states can be found here: [E_PackML_State (ENUM)](/PLC-Library-documentation/GBL-library/POUs/5_Auxiliary/PackML/_DUTs/E_PackML_State-\(ENUM\)).

<img src="https://github.com/user-attachments/assets/f073dd9d-88fa-4398-8a12-96a993eaef4a" />

## Modes
At the states 'Undefined', 'Idle', 'Aborted' and 'Stopped' is it possible to change the current mode. A mode change can be done by a request from the [Machine Controls Management](/PLC-Library-documentation/GBL-library/POUs/1_Management_Layer/MachineControlsManagement).
The list of available modes can be found here: [E_PackML_Mode (ENUM)](/PLC-Library-documentation/GBL-library/POUs/5_Auxiliary/PackML/_DUTs/E_PackML_Mode-\(ENUM\))
___
# Configuration options
The options are constants in a parameter list of the GBL library. For more information on how to change these constants check [How to change the value of constants in a library (parameter list)](/How-to/How-to-change-the-value-of-constants-in-a-library-\(parameter-list\)).

At [Param_PackML (Param)](/PLC-Library-documentation/GBL-library/PARAMs/Param_PackML-\(Param\)) at the PARAMs folder are the following parameters located:

## c_nMaxNrOfChildren
Set the maximum number of modules allowed to connect to a PackML status manager.

## c_nMaxNrOfChildrenPerParent
Set the maximum number of modules allowed to connected to any parent.

## c_nNrOfSubStates_Starting
Set the number of sub-states for the state 'Starting'. 
When this constant is set to '0' then there are no sub-states used. States are NOT synchronized with each other.
When this constant is set to '1' then there are no sub-states used. States are synchronized with each other.
When this constant is set to '2' or higher then the number of sub-states are used. States are synchronized with each other.

## c_nNrOfSubStates_Unholding
Set the number of sub-states for the state 'Unholding'. 
See [c_nNrOfSubStates_Starting](/How-to/How-to-use-and-configure-PackML#c_nNrOfSubStates_Starting) for value information.

## c_nNrOfSubStates_Unsuspending
Set the number of sub-states for the state 'Unsuspending'. 
See [c_nNrOfSubStates_Starting](/How-to/How-to-use-and-configure-PackML#c_nNrOfSubStates_Starting) for value information.

</div>

---