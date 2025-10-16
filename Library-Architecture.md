# Library Architecture

This page provides an overview of the Gain Beckhoff Library ecosystem, showing how different libraries depend on each other.

## Dependency Graph

The following diagram shows the relationships between libraries:

```mermaid
graph TD
    GBL["GBL"]:::core
    GBL_Camming["GBL_Camming"]:::module
    GBL_FlyingSaw["GBL_FlyingSaw"]:::module
    GBL_HMI["GBL_HMI"]:::module
    GBL_XTS["GBL_XTS"]:::module
    GBL_HMI --> GBL
    GBL_FlyingSaw --> GBL
    GBL_Camming --> GBL
    GBL_XTS --> GBL

    classDef base fill:#e1f5e1,stroke:#4caf50,stroke-width:3px
    classDef core fill:#e3f2fd,stroke:#2196f3,stroke-width:3px
    classDef module fill:#fff3e0,stroke:#ff9800,stroke-width:2px
```

### Legend

- **Green boxes**: Base libraries (foundational components)
- **Blue boxes**: Core libraries (main functionality)
- **Orange boxes**: Specialized modules (specific applications)
- **Arrows**: Dependencies (pointing from dependent to dependency)

## Library Descriptions

### [GBL](GBL-library)
_No description available_

**Dependencies:**
- Gain Beckhoff Base Library

**Used By:**
- [GBL_HMI](GBL_HMI-library)
- [GBL_FlyingSaw](GBL_FlyingSaw-library)
- [GBL_Camming](GBL_Camming-library)
- [GBL_XTS](GBL_XTS-library)

### [GBL_Camming](GBL_Camming-library)
_No description available_

**Dependencies:**
- [Gain Beckhoff Library](GBL-library)

### [GBL_FlyingSaw](GBL_FlyingSaw-library)
_No description available_

**Dependencies:**
- [Gain Beckhoff Library](GBL-library)

### [GBL_HMI](GBL_HMI-library)
_No description available_

**Dependencies:**
- [Gain Beckhoff Library](GBL-library)

### [GBL_XTS](GBL_XTS-library)
_No description available_

**Dependencies:**
- [Gain Beckhoff Library](GBL-library)

## External Dependencies

The following external libraries (primarily from Beckhoff) are used across the Gain library ecosystem:

- **System_VisuElemMeter** (`VisuElemMeter`) - System
- **System_VisuElemTextEditor** (`VisuElemTextEditor`) - System
- **System_VisuElems** (`VisuElems`) - System
- **System_VisuElemsSpecialControls** (`VisuElemsSpecialControls`) - System
- **System_VisuElemsWinControls** (`VisuElemsWinControls`) - System
- **System_VisuInputs** (`VisuInputs`) - System
- **System_VisuNativeControl** (`VisuNativeControl`) - System
- **Tc2_EtherCAT** (`Tc2_EtherCAT`) - Beckhoff Automation GmbH
- **Tc2_IoFunctions** (`Tc2_IoFunctions`) - Beckhoff Automation GmbH
- **Tc2_MC2** (`Tc2_MC2`) - Beckhoff Automation GmbH
- **Tc2_MC2_Camming** (`Tc2_MC2_Camming`) - Beckhoff Automation GmbH
- **Tc2_MC2_Drive** (`Tc2_MC2_Drive`) - Beckhoff Automation GmbH
- **Tc2_MC2_FlyingSaw** (`Tc2_MC2_FlyingSaw`) - Beckhoff Automation GmbH
- **Tc2_Math** (`Tc2_Math`) - Beckhoff Automation GmbH
- **Tc2_Standard** (`Tc2_Standard`) - Beckhoff Automation GmbH
- **Tc2_System** (`Tc2_System`) - Beckhoff Automation GmbH
- **Tc2_TcpIp** (`Tc2_TcpIp`) - Beckhoff Automation GmbH
- **Tc2_Utilities** (`Tc2_Utilities`) - Beckhoff Automation GmbH
- **Tc2_XmlDataSrv** (`Tc2_XmlDataSrv`) - Beckhoff Automation GmbH
- **Tc3_EventLogger** (`Tc3_EventLogger`) - Beckhoff Automation GmbH
- **Tc3_McCollisionAvoidance** (`Tc3_McCollisionAvoidance`) - Beckhoff Automation GmbH
- **Tc3_McCoordinatedMotion** (`Tc3_McCoordinatedMotion`) - Beckhoff Automation GmbH
- **Tc3_Module** (`Tc3_Module`) - Beckhoff Automation GmbH
- **Tc3_XTS_Utility** (`Tc3_XTS_Utility`) - Beckhoff Automation GmbH
