
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/Light/FB_Light.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/Light/FB_Light.TcPOU)

# FB_Light (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Locals](#locals)- [Methods](#methods)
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
| [p_itfConfig](ITF_Light_Config-%28ITF%29-GSBF_Common) | Property | ITF_Light_Config | FB_Light | Gets the interface to the configuration |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GSBF_Common)
## Inputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `i_bReqLightOn` | `BOOL` | Request light on |
| `i_bReqFlashLight` | `BOOL` | Request light on (flashing) |

## Outputs

| Name | Type | Description |
| ---- | ---- | ----------- |
| `q_bStaLightOn` | `BOOL` | Status of the Light in button |


## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_itfConfig` | [ITF_Light_Config](ITF_Light_Config-%28ITF%29-GSBF_Common) | Configuration struct as an interface |
| `s_fbConfig` | [FB_Light_Config](FB_Light_Config-%28POU%29-GSBF_Common) |  |
| `s_itfStatistics` | [ITF_BaseExt_Statistics](ITF_BaseExt_Statistics-%28ITF%29-GSBF_Common) | Statistics |
| `s_fbStatistics` | [FB_BaseExt_Statistics](FB_BaseExt_Statistics-%28POU%29-GSBF_Common) |  |
| `s_bReqPulseLightOn` | `BOOL` | Request Light flashing, this variable is flashing |
| `s_bSetLightOn` | `BOOL` |  |
| `s_fbLight` | [FB_DigitalOutput](FB_DigitalOutput-%28POU%29-GSBF_Common) | Output Light in pushbutton |
| `s_tonFbLightOn` | `TON` | Timers |
| `s_tonFbLightOff` | `TON` |  |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfConfig` | `ITF_Light_Config` | FB_Light | Gets the interface to the configuration |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
