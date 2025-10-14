# GBL_HMI Library

**Version:** 1.3.3.0


---

## � Dependencies


### Library Dependencies

**Internal Gain Libraries:**
- **Gain Beckhoff Library** (`GBL`)

**External Libraries:**
- **Tc2_Math** (`Tc2_Math`)
- **Tc2_MC2** (`Tc2_MC2`)
- **Tc2_Standard** (`Tc2_Standard`)
- **Tc2_System** (`Tc2_System`)
- **Tc3_Module** (`Tc3_Module`)


### Used By
_No libraries depend on this library._


---

## �📂 File Structure

```
GBL_HMI/
├── POUs/
│   ├── 📄 FB_AlarmHandler_HmiGain
│   ├── 📄 FB_HMI_MachineControlsManager_StartStopMode
│   ├── 📄 FB_HmiButton
│   ├── 📄 FB_HmiLed
│   ├── 📄 HMI_CM_MotorDol_AF_Gain
│   ├── 📄 HMI_CM_MotorDol_Gain
│   ├── 📄 HMI_CM_Servo_Gain
│   ├── 📄 HMI_CM_Valve_Gain
│   ├── 📄 PRG_AlarmManager_HmiGain
├── DUTs/
│   ├── 📄 E_Hmi_ButtonType
│   ├── 📄 E_HMI_CM_Servo_MoveAbsMode_Direction
│   ├── 📄 E_HMI_CM_Servo_Seq_Buttons
│   ├── 📄 E_Hmi_Color
│   ├── 📄 ST_AddVal_Alarm
│   ├── 📄 ST_Cfg_Alarm
│   ├── 📄 ST_FromHmi
│   ├── 📄 ST_Hmi_Button
│   ├── 📄 ST_HMI_CM_MotorDol_AF_Parameters
│   ├── 📄 ST_HMI_CM_MotorDol_AF_Values
│   ├── 📄 ST_HMI_CM_Servo_Parameters
│   ├── 📄 ST_HMI_CM_Servo_Values
│   ├── 📄 ST_Hmi_Led
│   ├── 📄 ST_HmiLedStatus
│   ├── 📄 ST_Parameter_DINT_Hmi
│   ├── 📄 ST_Parameter_INT_Hmi
│   ├── 📄 ST_Parameter_LREAL_Hmi
│   ├── 📄 ST_Parameter_REAL_Hmi
│   ├── 📄 ST_Parameter_UDINT_Hmi
│   ├── 📄 ST_ToHmi
└── GVLs/
    ├── 📄 GVL_GBL_AlarmHmi
    ├── 📄 Param_GBL_AlarmHmi
```

---

## 🔧 POUs (Program Organization Units)

### Function Blocks (FB)
- [FB_AlarmHandler_HmiGain](FB_AlarmHandler_HmiGain-(POU)-GBL_HMI)
- [FB_HMI_MachineControlsManager_StartStopMode](FB_HMI_MachineControlsManager_StartStopMode-(POU)-GBL_HMI)
- [FB_HmiButton](FB_HmiButton-(POU)-GBL_HMI)
- [FB_HmiLed](FB_HmiLed-(POU)-GBL_HMI)
- [HMI_CM_MotorDol_AF_Gain](HMI_CM_MotorDol_AF_Gain-(POU)-GBL_HMI)
- [HMI_CM_MotorDol_Gain](HMI_CM_MotorDol_Gain-(POU)-GBL_HMI)
- [HMI_CM_Servo_Gain](HMI_CM_Servo_Gain-(POU)-GBL_HMI)
- [HMI_CM_Valve_Gain](HMI_CM_Valve_Gain-(POU)-GBL_HMI)

### Functions (FUN)
_No Functions found._

### Programs (PRG)
- [PRG_AlarmManager_HmiGain](PRG_AlarmManager_HmiGain-(POU)-GBL_HMI)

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
- [ST_AddVal_Alarm](ST_AddVal_Alarm-(DUT)-GBL_HMI)
- [ST_Cfg_Alarm](ST_Cfg_Alarm-(DUT)-GBL_HMI)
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

- [GVL_GBL_AlarmHmi](GVL_GBL_AlarmHmi-(GVL)-GBL_HMI)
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