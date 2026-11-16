
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_FB_MachineControlsManager_PushButtonControls_Hardware (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/PushButtonControl/_Hardware/ITF_FB_MachineControlsManager_PushButtonControls_Hardware.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/PushButtonControl/_Hardware/ITF_FB_MachineControlsManager_PushButtonControls_Hardware.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_FB_MachineControlsManager_PushButtonControls_Hardware {
        <<interface>>
        +p_itfDiBtnStart : ITF_DigitalInput
        +p_itfDiBtnStop : ITF_DigitalInput
        +p_itfDoStartButtonLight : ITF_DigitalOutput
        +p_itfDoStopButtonLight : ITF_DigitalOutput
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_FB_MachineControlsManager_PushButtonControls_Hardware:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_itfDiBtnStart` | [ITF_DigitalInput](ITF_DigitalInput-%28ITF%29-GSBF_Common) | Get/Set hardware interface |
| `p_itfDiBtnStop` | [ITF_DigitalInput](ITF_DigitalInput-%28ITF%29-GSBF_Common) | Get/Set hardware interface |
| `p_itfDoStartButtonLight` | [ITF_DigitalOutput](ITF_DigitalOutput-%28ITF%29-GSBF_Common) | Get/Set hardware interface |
| `p_itfDoStopButtonLight` | [ITF_DigitalOutput](ITF_DigitalOutput-%28ITF%29-GSBF_Common) | Get/Set hardware interface |
