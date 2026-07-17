

# GSBF_HMI Library

**Version:** 1.3.0.0

Gain Standard Beckhoff Framework or GSBF in shorthand. © 2025 Gain Automation Technology B.V. – MIT License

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
- [📁 1. Management Layer](1_Management_Layer-GSBF_HMI)
- [📁 4. Control Modules](4_Control_Modules-GSBF_HMI)
- [📁 5. Auxiliary](5_Auxiliary-GSBF_HMI)


---

## Structure

<div>
<p><em>Source:</em> <code>/home/runner/work/GSBF_Automation/GSBF_Automation/GSBF_HMI/GSBF_HMI</code></p>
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
<li><details><summary>HMI_CM_Base</summary>
<ul>
<li>HMI_CM_Base.TcPOU</li>
</ul>
</details></li>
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
<li>HMI_CM_Servo.TcPOU</li>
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
<ul>
<li><details><summary>DUT</summary>
<ul>
<li>ST_HMI_CM_Valve_Values.TcDUT</li>
</ul>
</details></li>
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


---

<details><summary><strong>🔧 POUs</strong> (8)</summary>

### Function Blocks (FB)
- [FB_HMI_MachineControlsManager_StartStopMode](FB_HMI_MachineControlsManager_StartStopMode-(POU)-GSBF_HMI)
- [FB_HmiButton](FB_HmiButton-(POU)-GSBF_HMI)
- [FB_HmiLed](FB_HmiLed-(POU)-GSBF_HMI)
- [HMI_CM_Base](HMI_CM_Base-(POU)-GSBF_HMI)
- [HMI_CM_MotorDol](HMI_CM_MotorDol-(POU)-GSBF_HMI)
- [HMI_CM_MotorDol_AF](HMI_CM_MotorDol_AF-(POU)-GSBF_HMI)
- [HMI_CM_Servo](HMI_CM_Servo-(POU)-GSBF_HMI)
- [HMI_CM_Valve](HMI_CM_Valve-(POU)-GSBF_HMI)

### Functions (FUN)
_No Functions found._

### Programs (PRG)
_No Programs found._

### Other POUs
_No other POUs found._


</details>


---

<details><summary><strong>📊 Data Types (DUTs)</strong> (18)</summary>

### Enumerations (ENUM)
- [E_HMI_CM_Servo_MoveAbsMode_Direction](E_HMI_CM_Servo_MoveAbsMode_Direction-(DUT)-GSBF_HMI)
- [E_HMI_CM_Servo_Seq_Buttons](E_HMI_CM_Servo_Seq_Buttons-(DUT)-GSBF_HMI)
- [E_Hmi_Color](E_Hmi_Color-(DUT)-GSBF_HMI)
- [E_HmiButtonType](E_HmiButtonType-(DUT)-GSBF_HMI)

### Structures (STRUCT)
- [ST_HMI_CM_MotorDol_AF_Parameters](ST_HMI_CM_MotorDol_AF_Parameters-(DUT)-GSBF_HMI)
- [ST_HMI_CM_MotorDol_AF_Values](ST_HMI_CM_MotorDol_AF_Values-(DUT)-GSBF_HMI)
- [ST_HMI_CM_Servo_Parameters](ST_HMI_CM_Servo_Parameters-(DUT)-GSBF_HMI)
- [ST_HMI_CM_Servo_Values](ST_HMI_CM_Servo_Values-(DUT)-GSBF_HMI)
- [ST_HMI_CM_Valve_Values](ST_HMI_CM_Valve_Values-(DUT)-GSBF_HMI)
- [ST_HmiButton](ST_HmiButton-(DUT)-GSBF_HMI)
- [ST_HmiButtonFromHmi](ST_HmiButtonFromHmi-(DUT)-GSBF_HMI)
- [ST_HmiButtonToHmi](ST_HmiButtonToHmi-(DUT)-GSBF_HMI)
- [ST_HmiLed](ST_HmiLed-(DUT)-GSBF_HMI)
- [ST_Parameter_DINT_Hmi](ST_Parameter_DINT_Hmi-(DUT)-GSBF_HMI)
- [ST_Parameter_INT_Hmi](ST_Parameter_INT_Hmi-(DUT)-GSBF_HMI)
- [ST_Parameter_LREAL_Hmi](ST_Parameter_LREAL_Hmi-(DUT)-GSBF_HMI)
- [ST_Parameter_REAL_Hmi](ST_Parameter_REAL_Hmi-(DUT)-GSBF_HMI)
- [ST_Parameter_UDINT_Hmi](ST_Parameter_UDINT_Hmi-(DUT)-GSBF_HMI)

### Unions (UNION)
_No Unions found._

### Other Data Types
_No other Data Types found._


</details>


</details>


---

<details><summary><strong>🌐 Global Variable Lists (GVLs)</strong> (1)</summary>

- [Param_GBL_AlarmHmi](Param_GBL_AlarmHmi-(GVL)-GSBF_HMI)


</details>


---

<details><summary><strong>⚙️ Parameter Lists</strong> (1)</summary>

- [Param_GBL_AlarmHmi](Param_GBL_AlarmHmi-(GVL)-GSBF_HMI)


</details>

---


## 🔗 Quick Links

- [📄 All POUs Overview](All-POUs)
- [📄 All Data Types Overview](All-Data-Types)
- [📄 All GVLs Overview](All-GVLs)
- [📄 All Interfaces Overview](Interfaces)
- [🏠 Return to Home](Home)
- [📚 Library Documentation](PLC-Library-documentation)