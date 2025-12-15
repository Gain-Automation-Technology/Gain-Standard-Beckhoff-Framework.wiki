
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

<details>
<summary><strong>p_aItfDiBtnStart</strong> : <a href="ITF_DigitalInput_Config-%28ITF%29-GSBF_Common">ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStartButtons] OF ITF_DigitalInput_Config</a></summary>

```st
PROPERTY p_aItfDiBtnStart : ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStartButtons] OF ITF_DigitalInput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_aItfDiBtnStop</strong> : <a href="ITF_DigitalInput_Config-%28ITF%29-GSBF_Common">ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStopButtons] OF ITF_DigitalInput_Config</a></summary>

```st
PROPERTY p_aItfDiBtnStop : ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStopButtons] OF ITF_DigitalInput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfDoStartButtonLight</strong> : <a href="ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common">ITF_DigitalOutput_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfDoStartButtonLight : ITF_DigitalOutput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfDoStopButtonLight</strong> : <a href="ITF_DigitalOutput_Config-%28ITF%29-GSBF_Common">ITF_DigitalOutput_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfDoStopButtonLight : ITF_DigitalOutput_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_itfStackLight</strong> : <a href="ITF_StackLight_Config-%28ITF%29-GSBF_Common">ITF_StackLight_Config</a></summary>

Get/Set configuration

```st
PROPERTY p_itfStackLight : ITF_StackLight_Config
```

**Access:** Read/Write

</details>

<details>
<summary><strong>p_tmStartButtonLight_FlashTime</strong> : TIME</summary>

Get/Set configuration

```st
PROPERTY p_tmStartButtonLight_FlashTime : TIME
```

**Access:** Read/Write

</details>

