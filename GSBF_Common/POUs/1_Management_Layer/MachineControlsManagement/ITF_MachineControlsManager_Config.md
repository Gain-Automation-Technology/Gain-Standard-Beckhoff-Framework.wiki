
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_MachineControlsManager_Config (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/_Config/ITF_MachineControlsManager_Config.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/1_Management_Layer/MachineControlsManagement/_Config/ITF_MachineControlsManager_Config.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_MachineControlsManager_Config {
        <<interface>>
        +p_aItfDiBtnStart : ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStartButtons] OF ITF_DigitalInput_Config
        +p_aItfDiBtnStop : ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStopButtons] OF ITF_DigitalInput_Config
        +p_itfDoStartButtonLight : ITF_DigitalOutput_Config
        +p_itfDoStopButtonLight : ITF_DigitalOutput_Config
        +p_itfStackLight : ITF_StackLight_Config
        +p_tmStartButtonLight_FlashTime : TIME
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_MachineControlsManager_Config:::interfaceClass
```

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_aItfDiBtnStart` | [ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStartButtons] OF ITF_DigitalInput_Config](GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/_Config/ITF_DigitalInput_Config) |  |
| `p_aItfDiBtnStop` | [ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStopButtons] OF ITF_DigitalInput_Config](GSBF_Common/POUs/5_Auxiliary/IO/DigitalInput/_Config/ITF_DigitalInput_Config) |  |
| `p_itfDoStartButtonLight` | [ITF_DigitalOutput_Config](GSBF_Common/POUs/5_Auxiliary/IO/DigitalOutput/_Config/ITF_DigitalOutput_Config) | Get/Set configuration |
| `p_itfDoStopButtonLight` | [ITF_DigitalOutput_Config](GSBF_Common/POUs/5_Auxiliary/IO/DigitalOutput/_Config/ITF_DigitalOutput_Config) | Get/Set configuration |
| `p_itfStackLight` | [ITF_StackLight_Config](GSBF_Common/POUs/5_Auxiliary/StackLight/_Config/ITF_StackLight_Config) | Get/Set configuration |
| `p_tmStartButtonLight_FlashTime` | `TIME` | Get/Set configuration |
