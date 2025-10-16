# GBL_XTS Library

**Version:** 0.0.2.0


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
- **Tc3_EventLogger** (`Tc3_EventLogger`)
- **Tc3_McCollisionAvoidance** (`Tc3_McCollisionAvoidance`)
- **Tc3_McCoordinatedMotion** (`Tc3_McCoordinatedMotion`)
- **Tc3_Module** (`Tc3_Module`)
- **Tc3_XTS_Utility** (`Tc3_XTS_Utility`)


### Used By
_No libraries depend on this library._


---

## �📂 File Structure

```
GBL_XTS/
├── POUs/
│   ├── 📄 CM_MotionGroup_Base
│   ├── 📄 CM_Servo_CaAddon
│   ├── 📄 CM_XTS_Mover
│   ├── 📄 FB_XTS_Environment
│   ├── 📄 FB_XTS_Manager
│   ├── 📄 FB_XTS_Station_Base
├── DUTs/
│   ├── 📄 E_CM_MotionGroup_Base_Seq_Base
│   ├── 📄 E_CM_XTS_Mover_Status
│   ├── 📄 E_FB_XTS_Environment_Seq_Base
│   ├── 📄 E_FB_XTS_Environment_Seq_Main
│   ├── 📄 E_XTS_MoverToPosition_Seq
│   ├── 📄 E_XTS_StationStatus
│   ├── 📄 ST_CM_MotionGroup_Base_Config
│   ├── 📄 ST_FB_XTS_Environment_Config
│   ├── 📄 ST_FB_XTS_Station_Base_Config
└── GVLs/
    ├── 📄 Param_XTS
```

---

## 🔧 POUs (Program Organization Units)

### Function Blocks (FB)
- [CM_MotionGroup_Base](CM_MotionGroup_Base-(POU)-GBL_XTS)
- [CM_Servo_CaAddon](CM_Servo_CaAddon-(POU)-GBL_XTS)
- [CM_XTS_Mover](CM_XTS_Mover-(POU)-GBL_XTS)
- [FB_XTS_Environment](FB_XTS_Environment-(POU)-GBL_XTS)
- [FB_XTS_Manager](FB_XTS_Manager-(POU)-GBL_XTS)
- [FB_XTS_Station_Base](FB_XTS_Station_Base-(POU)-GBL_XTS)

### Functions (FUN)
_No Functions found._

### Programs (PRG)
_No Programs found._

### Other POUs
_No other POUs found._


---

## 📊 Data Types (DUTs)

### Enumerations (ENUM)
- [E_CM_MotionGroup_Base_Seq_Base](E_CM_MotionGroup_Base_Seq_Base-(DUT)-GBL_XTS)
- [E_CM_XTS_Mover_Status](E_CM_XTS_Mover_Status-(DUT)-GBL_XTS)
- [E_FB_XTS_Environment_Seq_Base](E_FB_XTS_Environment_Seq_Base-(DUT)-GBL_XTS)
- [E_FB_XTS_Environment_Seq_Main](E_FB_XTS_Environment_Seq_Main-(DUT)-GBL_XTS)
- [E_XTS_MoverToPosition_Seq](E_XTS_MoverToPosition_Seq-(DUT)-GBL_XTS)
- [E_XTS_StationStatus](E_XTS_StationStatus-(DUT)-GBL_XTS)

### Structures (STRUCT)
- [ST_CM_MotionGroup_Base_Config](ST_CM_MotionGroup_Base_Config-(DUT)-GBL_XTS)
- [ST_FB_XTS_Environment_Config](ST_FB_XTS_Environment_Config-(DUT)-GBL_XTS)
- [ST_FB_XTS_Station_Base_Config](ST_FB_XTS_Station_Base_Config-(DUT)-GBL_XTS)

### Unions (UNION)
_No Unions found._

### Other Data Types
_No other Data Types found._


---

## 🌐 Global Variable Lists (GVLs)

- [Param_XTS](Param_XTS-(GVL)-GBL_XTS)


---

## ⚙️ Parameter Lists

- [Param_XTS](Param_XTS-(GVL)-GBL_XTS)


---


## 🔗 Quick Links

- [📄 All POUs Overview](POUs)
- [📄 All Data Types Overview](Data-Types)
- [🏠 Return to Home](Home)
- [📚 Library Documentation](PLC-Library-documentation)