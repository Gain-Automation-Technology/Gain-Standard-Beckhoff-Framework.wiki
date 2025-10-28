

<div style="margin-bottom: 12px;">
	<a href="PLC-Library-documentation" style="text-decoration:none;">⬅️ Back to PLC Library documentation</a>
</div>

# GBL_HMI Library

**Version:** 1.3.4.0


---

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="POUs-GBL_HMI.md" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL_HMI)</a>
	<a href="Data-Types-GBL_HMI.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">Data Types (GBL_HMI)</a>
	<a href="GVLs.md#GBL_HMI" style="background: #28a745; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">Global Variables (GBL_HMI)</a>
	<a href="Interfaces.md#GBL_HMI" style="background: #17a2b8; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">Interfaces (GBL_HMI)</a>
</div>

## � Dependencies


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

## 🔧 POUs (Program Organization Units)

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


---

## 📊 Data Types (DUTs)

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


---

## 🌐 Global Variable Lists (GVLs)

- [Param_GBL_AlarmHmi](Param_GBL_AlarmHmi-(GVL)-GBL_HMI)


---

## ⚙️ Parameter Lists

- [Param_GBL_AlarmHmi](Param_GBL_AlarmHmi-(GVL)-GBL_HMI)


---


## 🔗 Quick Links

- [📄 All POUs Overview](POUs)
- [📄 All Data Types Overview](Data-Types)
- [🏠 Return to Home](Home)
- [📚 Library Documentation](PLC-Library-documentation)