
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/1_Management_Layer/MachineControlsManagement/_Config/FB_MachineControlsManager_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/1_Management_Layer/MachineControlsManagement/_Config/FB_MachineControlsManager_Config.TcPOU)

# FB_MachineControlsManager_Config (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

## Class Diagram

```mermaid
classDiagram
    class FB_MachineControlsManager_Config {
        +m_Main() : FB_Base
        +p_aItfDiBtnStart
        +p_aItfDiBtnStop
        +p_itfDoStartButtonLight
        +p_itfDoStopButtonLight
        +p_itfStackLight
        +p_tmStartButtonLight_FlashTime
        +p_sInstancePath : FB_Base
        +s_aItfDiBtnStart : ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStartButtons] OF ITF_DigitalInput_Config
        +s_aItfDiBtnStop : ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStopButtons] OF ITF_DigitalInput_Config
        +s_itfDoStartButtonLight : ITF_DigitalOutput_Config
        +s_itfDoStopButtonLight : ITF_DigitalOutput_Config
        +s_tmStartButtonLight_FlashTime : TIME
        +s_itfStackLight : ITF_StackLight_Config
    }

    class FB_BaseExt_Config {
    }

    FB_MachineControlsManager_Config --|> FB_BaseExt_Config : extends

    class ITF_MachineControlsManager_Config {
        <<interface>>
    }

    FB_MachineControlsManager_Config ..|> ITF_MachineControlsManager_Config : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GBL) | Main method of the FB |
| [p_aItfDiBtnStart](ITF_DigitalInput_Config-%28ITF%29-GBL) | Property | ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStartButtons] OF ITF_DigitalInput_Config | FB_MachineControlsManager_Config | Get/Set configuration |
| [p_aItfDiBtnStop](ITF_DigitalInput_Config-%28ITF%29-GBL) | Property | ARRAY[1..Param_Machine.c_nMachineControlsManager_NrOfStopButtons] OF ITF_DigitalInput_Config | FB_MachineControlsManager_Config | Get/Set configuration |
| [p_itfDoStartButtonLight](ITF_DigitalOutput_Config-%28ITF%29-GBL) | Property | ITF_DigitalOutput_Config | FB_MachineControlsManager_Config | Get/Set configuration |
| [p_itfDoStopButtonLight](ITF_DigitalOutput_Config-%28ITF%29-GBL) | Property | ITF_DigitalOutput_Config | FB_MachineControlsManager_Config | Get/Set configuration |
| [p_itfStackLight](ITF_StackLight_Config-%28ITF%29-GBL) | Property | ITF_StackLight_Config | FB_MachineControlsManager_Config | Get/Set configuration |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |
| p_tmStartButtonLight_FlashTime | Property | TIME | FB_MachineControlsManager_Config | Get/Set configuration |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt_Config](FB_BaseExt_Config-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GBL">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
