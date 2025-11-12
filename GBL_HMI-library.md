
<div style="margin-bottom: 12px;">
	<a href="PLC-Library-documentation" style="text-decoration:none;">⬅️ Back to PLC Library documentation</a>
</div>

# GBL_HMI Library

**Version:** 1.3.4.0


---

## Dependencies


### Library Dependencies

**Internal Gain Libraries:**
- **Gain Beckhoff Library** (`GBL`)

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

## Structure

<div>
<p><em>Source:</em> <code>D:/a/Gain-Beckhoff-Library-v2/Gain-Beckhoff-Library-v2/GBL_HMI/GBL_HMI</code></p>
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
<li>Param_GBL_AlarmHmi.TcGVL</li>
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
<li>E_Hmi_ButtonType.TcDUT</li>
<li>E_Hmi_Color.TcDUT</li>
<li>ST_FromHmi.TcDUT</li>
<li>ST_Hmi_Button.TcDUT</li>
<li>ST_ToHmi.TcDUT</li>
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
<li>ST_Hmi_Led.TcDUT</li>
<li>ST_HmiLedStatus.TcDUT</li>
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

## 📁 Major Categories

### Primary Library Sections
- [📁 1. Management Layer](POUs-1_Management_Layer-GBL_HMI)
- [📁 4. Control Modules](POUs-4_Control_Modules-GBL_HMI)
- [📁 5. Auxiliary](POUs-5_Auxiliary-GBL_HMI)


---

<details><summary><strong>🔧 POUs</strong> (7)</summary>

### Function Blocks (FB)
- [FB_HMI_MachineControlsManager_StartStopMode](FB_HMI_MachineControlsManager_StartStopMode-(POU)-GBL_HMI)
- [FB_HmiButton](FB_HmiButton-(POU)-GBL_HMI)
- [FB_HmiLed](FB_HmiLed-(POU)-GBL_HMI)
- [HMI_CM_MotorDol](HMI_CM_MotorDol-(POU)-GBL_HMI)
- [HMI_CM_MotorDol_AF](HMI_CM_MotorDol_AF-(POU)-GBL_HMI)
- [HMI_CM_ServoAX8000](HMI_CM_ServoAX8000-(POU)-GBL_HMI)
- [HMI_CM_Valve](HMI_CM_Valve-(POU)-GBL_HMI)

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
- [E_Hmi_ButtonType](E_Hmi_ButtonType-(DUT)-GBL_HMI)
- [E_HMI_CM_Servo_MoveAbsMode_Direction](E_HMI_CM_Servo_MoveAbsMode_Direction-(DUT)-GBL_HMI)
- [E_HMI_CM_Servo_Seq_Buttons](E_HMI_CM_Servo_Seq_Buttons-(DUT)-GBL_HMI)
- [E_Hmi_Color](E_Hmi_Color-(DUT)-GBL_HMI)

### Structures (STRUCT)
- [ST_FromHmi](ST_FromHmi-(DUT)-GBL_HMI)
- [ST_Hmi_Button](ST_Hmi_Button-(DUT)-GBL_HMI)
- [ST_HMI_CM_MotorDol_AF_Parameters](ST_HMI_CM_MotorDol_AF_Parameters-(DUT)-GBL_HMI)
- [ST_HMI_CM_MotorDol_AF_Values](ST_HMI_CM_MotorDol_AF_Values-(DUT)-GBL_HMI)
- [ST_HMI_CM_Servo_Parameters](ST_HMI_CM_Servo_Parameters-(DUT)-GBL_HMI)
- [ST_HMI_CM_Servo_Values](ST_HMI_CM_Servo_Values-(DUT)-GBL_HMI)
- [ST_Hmi_Led](ST_Hmi_Led-(DUT)-GBL_HMI)
- [ST_HmiLedStatus](ST_HmiLedStatus-(DUT)-GBL_HMI)
- [ST_Parameter_DINT_Hmi](ST_Parameter_DINT_Hmi-(DUT)-GBL_HMI)
- [ST_Parameter_INT_Hmi](ST_Parameter_INT_Hmi-(DUT)-GBL_HMI)
- [ST_Parameter_LREAL_Hmi](ST_Parameter_LREAL_Hmi-(DUT)-GBL_HMI)
- [ST_Parameter_REAL_Hmi](ST_Parameter_REAL_Hmi-(DUT)-GBL_HMI)
- [ST_Parameter_UDINT_Hmi](ST_Parameter_UDINT_Hmi-(DUT)-GBL_HMI)
- [ST_ToHmi](ST_ToHmi-(DUT)-GBL_HMI)

### Unions (UNION)
_No Unions found._

### Other Data Types
_No other Data Types found._


 </details>

---

<details><summary><strong>🌐 Global Variable Lists (GVLs)</strong> (1)</summary>

- [Param_GBL_AlarmHmi](Param_GBL_AlarmHmi-(GVL)-GBL_HMI)


 </details>

---

<details><summary><strong>⚙️ Parameter Lists</strong> (1)</summary>

- [Param_GBL_AlarmHmi](Param_GBL_AlarmHmi-(GVL)-GBL_HMI)


 </details>

---


## 🔗 Quick Links

- [📄 All POUs Overview](POUs)
- [📄 All Data Types Overview](Data-Types)
- [🏠 Return to Home](Home)
- [📚 Library Documentation](PLC-Library-documentation)