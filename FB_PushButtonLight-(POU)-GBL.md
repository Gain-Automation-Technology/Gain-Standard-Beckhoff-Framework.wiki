

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_PushButtonLight (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/PushButtonLight/FB_PushButtonLight.TcPOU](GBL/POUs/5_Auxiliary/IO/PushButtonLight/FB_PushButtonLight.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Outputs](#outputs)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_PushButtonLight {
        +m_Main()
        +p_itfConfig
        +p_sInstancePath : FB_Base
        +i_bReqLightOn : BOOL
        +i_bReqFlashLight : BOOL
        +q_bStaInput : BOOL
        +q_bStaInputRaw : BOOL
        +q_bStaInputOsr : BOOL
        +q_bStaInputOsf : BOOL
        +q_bStaInputRawOsr : BOOL
        +q_bStaInputRawOsf : BOOL
    }

    class FB_BaseExt {
    }

    FB_PushButtonLight --|> FB_BaseExt : extends

    class ITF_PushButtonLight {
        <<interface>>
    }

    FB_PushButtonLight ..|> ITF_PushButtonLight : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_PushButtonLight | m_Main | Method | Main method of the FB |
| FB_PushButtonLight | p_itfConfig | Property |  |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt](FB_BaseExt-%28POU%29-GBL)
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bReqLightOn` | `BOOL` | `` | Request light on |
| `i_bReqFlashLight` | `BOOL` | `` | Request to flash light |

## Outputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `q_bStaInput` | `BOOL` | `` | Filtered value input (can be inverted) |
| `q_bStaInputRaw` | `BOOL` | `` | Raw value input (can be inverted), without filtering |
| `q_bStaInputOsr` | `BOOL` | `` | one shot rising edge value input |
| `q_bStaInputOsf` | `BOOL` | `` | one shot falling edge value input |
| `q_bStaInputRawOsr` | `BOOL` | `` | one shot rising edge raw value input, without filtering |
| `q_bStaInputRawOsf` | `BOOL` | `` | one shot falling edge raw value input, without filtering |



## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
