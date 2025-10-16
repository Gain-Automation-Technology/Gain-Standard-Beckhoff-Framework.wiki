<div style="margin-bottom: 12px;">
  <a href="../How-to" style="text-decoration:none;">⬅️ Back to How-to Guides</a>
</div>
<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 8px; margin-bottom: 24px; color: white;">
  <h1 style="margin: 0; color: white; font-size: 28px;">📚 use and configure PackML</h1>
  <p style="margin: 8px 0 0 0; opacity: 0.9; font-size: 16px;">Gain Beckhoff Library - How-to Guide</p>
</div>

<div style="background: #f8f9fa; border-left: 4px solid #28a745; padding: 16px; margin-bottom: 24px;">
  <strong>💡 Quick Navigation</strong><br>
  Use your browser's table of contents (Ctrl+F to search) or the section headers below to quickly jump to specific parts of this guide.
</div>

<div style="max-width: 900px; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; line-height: 1.6;">

___

___
# Introduction
The PackML can be configured to to the projects needs.
___
# How to use
## States
The PackML states model allows you to use different states, such as 'Idle', 'Starting', 'Execute', 'Stopping', etc. At each state a method is called at the units and EMs. So when the current state is 'Starting', then the method m_Starting is being called. When the StateComplete is activated, then the next state can become active. A parent can only go to the next state when all its children have reached or passed that state.

The list of available states can be found here: [E_PackML_State (ENUM)](/PLC-Library-documentation/GBL-library/POUs/5_Auxiliary/PackML/_DUTs/E_PackML_State-\(ENUM\)).

<div style="background: #fff3cd; border: 1px solid #ffeaa7; border-radius: 6px; padding: 12px; margin: 16px 0;">
  📷 <strong>Image Reference</strong><br>
  <em>This guide contains visual content from the original documentation.<br>
  Please refer to the TwinCAT project or contact the development team for screenshots.</em>
</div>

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

<div style="background: #f1f8ff; border: 1px solid #c5d6e8; border-radius: 6px; padding: 16px; margin-top: 32px;">
  <strong>📖 Need more help?</strong><br>
  <ul style="margin: 8px 0 0 0; padding-left: 20px;">
    <li>Check other <a href="../How-to.md">How-to guides</a></li>
    <li>Browse the <a href="../Home.md">library documentation</a></li>
    <li>Review the <a href="../Gain-PLC-Standard.md">PLC standards</a></li>
  </ul>
</div>