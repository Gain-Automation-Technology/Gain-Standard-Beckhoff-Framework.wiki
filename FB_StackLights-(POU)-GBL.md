
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/StackLight/FB_StackLights.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/StackLight/FB_StackLights.TcPOU)

# FB_StackLights (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_StackLights {
        +m_Main()
        +p_itfConfig
        +p_sInstancePath : FB_Base
        +i_bCmdHornOn_Continuous : BOOL
        +i_bCmdHornOn_Flashing : BOOL
        +i_bCmdRedLightOn_Continuous : BOOL
        +i_bCmdOrangeLightOn_Continuous : BOOL
        +i_bCmdBlueLightOn_Continuous : BOOL
        +i_bCmdGreenLightOn_Continuous : BOOL
        +i_bCmdWhiteLightOn_Continuous : BOOL
        +i_bCmdRedLightOn_Flashing : BOOL
        +i_bCmdOrangeLightOn_Flashing : BOOL
        +i_bCmdBlueLightOn_Flashing : BOOL
        +i_bCmdGreenLightOn_Flashing : BOOL
        +i_bCmdWhiteLightOn_Flashing : BOOL
        +s_itfConfig : ITF_StackLight_Config
        +s_fbConfig : FB_StackLight_Config
        +s_itfStatistics : ITF_BaseExt_Statistics
        +s_fbStatistics : FB_BaseExt_Statistics
        +s_fbDoHorn : FB_DigitalOutput
        +s_fbDoStackLight_Red : FB_DigitalOutput
        +s_fbDoStackLight_Orange : FB_DigitalOutput
        +s_fbDoStackLight_Blue : FB_DigitalOutput
        +s_fbDoStackLight_Green : FB_DigitalOutput
        +s_fbDoStackLight_White : FB_DigitalOutput
    }

    class FB_BaseExt {
    }

    FB_StackLights --|> FB_BaseExt : extends

    class ITF_StackLights {
        <<interface>>
    }

    FB_StackLights ..|> ITF_StackLights : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_bCmdBlueLightOn_Continuous | Input | BOOL | FB_StackLights |  |
| i_bCmdBlueLightOn_Flashing | Input | BOOL | FB_StackLights |  |
| i_bCmdGreenLightOn_Continuous | Input | BOOL | FB_StackLights |  |
| i_bCmdGreenLightOn_Flashing | Input | BOOL | FB_StackLights |  |
| i_bCmdHornOn_Continuous | Input | BOOL | FB_StackLights |  |
| i_bCmdHornOn_Flashing | Input | BOOL | FB_StackLights |  |
| i_bCmdOrangeLightOn_Continuous | Input | BOOL | FB_StackLights |  |
| i_bCmdOrangeLightOn_Flashing | Input | BOOL | FB_StackLights |  |
| i_bCmdRedLightOn_Continuous | Input | BOOL | FB_StackLights |  |
| i_bCmdRedLightOn_Flashing | Input | BOOL | FB_StackLights |  |
| i_bCmdWhiteLightOn_Continuous | Input | BOOL | FB_StackLights |  |
| i_bCmdWhiteLightOn_Flashing | Input | BOOL | FB_StackLights |  |
| m_Main | Method |  | FB_StackLights | Main method of the FB |
| [p_itfConfig](ITF_StackLight_Config-%28ITF%29-GBL) | Property | ITF_StackLight_Config | FB_StackLights | Gets the interface to the configuration |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GBL)
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bCmdHornOn_Continuous` | `BOOL` | `` |  |
| `i_bCmdHornOn_Flashing` | `BOOL` | `` |  |
| `i_bCmdRedLightOn_Continuous` | `BOOL` | `` |  |
| `i_bCmdOrangeLightOn_Continuous` | `BOOL` | `` |  |
| `i_bCmdBlueLightOn_Continuous` | `BOOL` | `` |  |
| `i_bCmdGreenLightOn_Continuous` | `BOOL` | `` |  |
| `i_bCmdWhiteLightOn_Continuous` | `BOOL` | `` |  |
| `i_bCmdRedLightOn_Flashing` | `BOOL` | `` |  |
| `i_bCmdOrangeLightOn_Flashing` | `BOOL` | `` |  |
| `i_bCmdBlueLightOn_Flashing` | `BOOL` | `` |  |
| `i_bCmdGreenLightOn_Flashing` | `BOOL` | `` |  |
| `i_bCmdWhiteLightOn_Flashing` | `BOOL` | `` |  |




## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
