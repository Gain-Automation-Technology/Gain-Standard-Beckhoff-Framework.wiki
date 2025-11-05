
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/Light/FB_Light.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/Light/FB_Light.TcPOU)

# FB_Light (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_Light {
        +m_Main()
        +p_itfConfig
        +p_sInstancePath : FB_Base
        +i_bReqLightOn : BOOL
        +i_bReqFlashLight : BOOL
        +q_bStaLightOn : BOOL
        +s_itfConfig : ITF_Light_Config
        +s_fbConfig : FB_Light_Config
        +s_itfStatistics : ITF_BaseExt_Statistics
        +s_fbStatistics : FB_BaseExt_Statistics
        +s_bReqPulseLightOn : BOOL
        +s_bSetLightOn : BOOL
        +s_fbLight : FB_DigitalOutput
        +s_tonFbLightOn : TON
        +s_tonFbLightOff : TON
    }

    class FB_BaseExt {
    }

    FB_Light --|> FB_BaseExt : extends

    class ITF_Light {
        <<interface>>
    }

    FB_Light ..|> ITF_Light : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| i_bReqFlashLight | Input | BOOL | FB_Light | Request light on (flashing) |
| i_bReqLightOn | Input | BOOL | FB_Light | Request light on |
| m_Main | Method |  | FB_Light | Main method of the FB |
| q_bStaLightOn | Output | BOOL | FB_Light | Status of the Light in button |
| [p_itfConfig](ITF_Light_Config-%28ITF%29-GBL) | Property | ITF_Light_Config | FB_Light | Gets the interface to the configuration |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GBL)
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqLightOn` | `BOOL` | `` | Request light on |
| `i_bReqFlashLight` | `BOOL` | `` | Request light on (flashing) |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaLightOn` | `BOOL` | `` | Status of the Light in button |



## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
