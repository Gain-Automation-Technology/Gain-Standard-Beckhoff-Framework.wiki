

<div style="margin-bottom: 12px;">
	<a href="PLC-Library-documentation" style="text-decoration:none;">⬅️ Back to PLC Library documentation</a>
</div>

# GSBF_HMI Library

**Version:** 1.0.2.0

Gain Standard Beckhoff Framework or GSBF in shorthand. Contains generic building blocks for implementing control software for machine and process installations.

---

## Dependencies


### Library Dependencies

**Internal Gain Libraries:**
- **GSBF_Common** (`GSBF_Common`)

**External Libraries:**
- **System_VisuElemMeter** (`VisuElemMeter`)
- **System_VisuElems** (`VisuElems`)
- **System_VisuElemsSpecialControls** (`VisuElemsSpecialControls`)
- **System_VisuElemsWinControls** (`VisuElemsWinControls`)
- **System_VisuElemTextEditor** (`VisuElemTextEditor`)
- **System_VisuInputs** (`VisuInputs`)
- **System_VisuNativeControl** (`VisuNativeControl`)
- **Tc2_Math** (`Tc2_Math`)
- **Tc2_MC2** (`Tc2_MC2`)
- **Tc2_Standard** (`Tc2_Standard`)
- **Tc2_System** (`Tc2_System`)
- **Tc3_Module** (`Tc3_Module`)


### Used By
_No libraries depend on this library._


---

## 📁 Major Categories

### Primary Library Sections
- [📁 1. Management Layer](POUs-1_Management_Layer-GSBF_HMI)
- [📁 4. Control Modules](POUs-4_Control_Modules-GSBF_HMI)
- [📁 5. Auxiliary](POUs-5_Auxiliary-GSBF_HMI)


---

## Structure

<div>
<p><em>Source:</em> <code>D:/a/GSBF_Automation/GSBF_Automation/GSBF_HMI/GSBF_HMI</code></p>
<ul>
<li><details><summary>Root files (1)</summary>
<ul>
<li>GlobalTextList.TcGTLO</li>
</ul>
</details></li>
<li><details><summary>DUTs</summary>
<ul>
<li>ST_Parameter_DINT_Hmi.TcDUT</li>
<li>ST_Parameter_INT_Hmi.TcDUT</li>
<li>ST_Parameter_LREAL_Hmi.TcDUT</li>
<li>ST_Parameter_REAL_Hmi.TcDUT</li>
<li>ST_Parameter_UDINT_Hmi.TcDUT</li>
</ul>
</details></li>
<li><details><summary>PARAMs</summary>
<ul>
<li>Param_GSBF_AlarmHmi.TcGVL</li>
</ul>
</details></li>
<li><details><summary>POUs</summary>
<ul>
<li><details><summary>1_Management_Layer</summary>
<ul>
<li><details><summary>MachineControlsManagement</summary>
<ul>
<li>FB_HMI_MachineControlsManager_StartStopMode.TcPOU</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>4_Control_Modules</summary>
<ul>
<li><details><summary>HMI_CM_MotorDol</summary>
<ul>
<li>HMI_CM_MotorDol.TcPOU</li>
</ul>
</details></li>
<li><details><summary>HMI_CM_MotorDol_AF</summary>
<ul>
<li>HMI_CM_MotorDol_AF.TcPOU</li>
</ul>
<ul>
<li><details><summary>DUT</summary>
<ul>
<li>ST_HMI_CM_MotorDol_AF_Parameters.TcDUT</li>
<li>ST_HMI_CM_MotorDol_AF_Values.TcDUT</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>HMI_CM_Servo</summary>
<ul>
<li>HMI_CM_ServoAX8000.TcPOU</li>
</ul>
<ul>
<li><details><summary>DUT</summary>
<ul>
<li>E_HMI_CM_Servo_MoveAbsMode_Direction.TcDUT</li>
<li>E_HMI_CM_Servo_Seq_Buttons.TcDUT</li>
<li>ST_HMI_CM_Servo_Parameters.TcDUT</li>
<li>ST_HMI_CM_Servo_Values.TcDUT</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>HMI_CM_Valve</summary>
<ul>
<li>HMI_CM_Valve.TcPOU</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>5_Auxiliary</summary>
<ul>
<li><details><summary>HMI</summary>
<ul>
<li><details><summary>Hmi_Button</summary>
<ul>
<li>FB_HmiButton.TcPOU</li>
</ul>
<ul>
<li><details><summary>DUTs</summary>
<ul>
<li>E_Hmi_Color.TcDUT</li>
<li>E_HmiButtonType.TcDUT</li>
<li>ST_HmiButton.TcDUT</li>
<li>ST_HmiButtonFromHmi.TcDUT</li>
<li>ST_HmiButtonToHmi.TcDUT</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>Hmi_Led</summary>
<ul>
<li>FB_HmiLed.TcPOU</li>
</ul>
<ul>
<li><details><summary>DUTs</summary>
<ul>
<li>ST_HmiLed.TcDUT</li>
<li>ST_HmiLedtoHmi.TcDUT</li>
</ul>
</details></li>
</ul>
</details></li>
</ul>
</details></li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>Visu's</summary>
<ul>
<li>Visu_CM_Motor.TcVIS</li>
<li>Visu_FB_Button.TcVIS</li>
<li>Visualization Manager.TcVMO</li>
</ul>
</details></li>
</ul>
</div>



## 🔗 Quick Links

- [📄 All POUs Overview](All-POUs)
- [📄 All Data Types Overview](All-Data-Types)
- [📄 All Interfaces Overview](All-Interfaces)
- [🏠 Return to Home](Home)
- [📚 Library Documentation](PLC-Library-documentation)