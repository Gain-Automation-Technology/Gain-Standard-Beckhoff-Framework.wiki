
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_FB_MachineControlsManager_PushButtonControls_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/PushButtonControl/_Config/ITF_FB_MachineControlsManager_PushButtonControls_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/PushButtonControl/_Config/ITF_FB_MachineControlsManager_PushButtonControls_Config.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_FB_MachineControlsManager_PushButtonControls_Config {
        <<interface>>
        +p_itfDiBtnStart : itf_DigitalInput_Config
        +p_itfDiBtnStop : itf_DigitalInput_Config
        +p_itfDoStartButtonLight : itf_DigitalOutput_Config
        +p_itfDoStopButtonLight : itf_DigitalOutput_Config
        +p_tmStartButtonLight_FlashTime : TIME
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_FB_MachineControlsManager_PushButtonControls_Config:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_itfDiBtnStart` | `itf_DigitalInput_Config` | Get/Set configuration |
| `p_itfDiBtnStop` | `itf_DigitalInput_Config` | Get/Set configuration |
| `p_itfDoStartButtonLight` | `itf_DigitalOutput_Config` | Get/Set configuration |
| `p_itfDoStopButtonLight` | `itf_DigitalOutput_Config` | Get/Set configuration |
| `p_tmStartButtonLight_FlashTime` | `TIME` | Get/Set configuration |
