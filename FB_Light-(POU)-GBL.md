

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_Light (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/Light/FB_Light.TcPOU](GBL/POUs/5_Auxiliary/IO/Light/FB_Light.TcPOU)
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

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_Light | m_Main | Method | Main method of the FB |
| FB_Light | p_itfConfig | Property |  |
| FB_Base | p_sInstancePath | Property |  |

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
