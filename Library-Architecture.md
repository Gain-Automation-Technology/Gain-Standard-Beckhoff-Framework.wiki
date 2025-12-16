# Library Architecture

This page provides an overview of the Gain Standard Beckhoff Framework ecosystem, showing how different libraries depend on each other.

## Dependency Graph

The following diagram shows the relationships between libraries:

```mermaid
graph TD
    GSBF_Camming["GSBF_Camming"]:::module
    GSBF_Common["GSBF_Common"]:::base
    GSBF_FlyingSaw["GSBF_FlyingSaw"]:::module
    GSBF_HMI["GSBF_HMI"]:::module
    GSBF_License["GSBF_License"]:::module
    GSBF_HMI --> GSBF_Common
    GSBF_FlyingSaw --> GSBF_Common
    GSBF_Camming --> GSBF_Common
    GSBF_License --> GSBF_Common

    classDef base fill:#e1f5e1,stroke:#4caf50,stroke-width:3px
    classDef module fill:#fff3e0,stroke:#ff9800,stroke-width:2px
```

### Legend

- **Green boxes**: Base libraries (foundational components)
- **Orange boxes**: Specialized modules (specific applications)
- **Arrows**: Dependencies (pointing from dependent to dependency)

## Library Descriptions

### [GSBF_Camming](GSBF_Camming-library)
Gain Standard Beckhoff Framework or GSBF in shorthand. Contains many generic building blocks for implementing control software for machine and process installations.

**Dependencies:**
- [GSBF_Common](GSBF_Common-library)

### [GSBF_Common](GSBF_Common-library)
Gain Standard Beckhoff Framework or GSBF in shorthand. Contains generic building blocks for implementing control software for machine and process installations.

**Used By:**
- [GSBF_HMI](GSBF_HMI-library)
- [GSBF_FlyingSaw](GSBF_FlyingSaw-library)
- [GSBF_Camming](GSBF_Camming-library)

### [GSBF_FlyingSaw](GSBF_FlyingSaw-library)
Gain Standard Beckhoff Framwork or GSBF in shorthand. Contains generic building blocks for implementing control software for machine and process installations.

**Dependencies:**
- [GSBF_Common](GSBF_Common-library)

### [GSBF_HMI](GSBF_HMI-library)
Gain Standard Beckhoff Framework or GSBF in shorthand. Contains generic building blocks for implementing control software for machine and process installations.

**Dependencies:**
- [GSBF_Common](GSBF_Common-library)

### [GSBF_License](GSBF_License-library)
Gain Standard Beckhoff Framwork or GSBF in shorthand. Contains generic building blocks for implementing control software for machine and process installations.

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
- **Tc3_Module** (`Tc3_Module`) - Beckhoff Automation GmbH
