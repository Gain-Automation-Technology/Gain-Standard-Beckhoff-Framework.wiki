

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# FB_StackLights (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/StackLight/FB_StackLights.TcPOU](GBL/POUs/5_Auxiliary/StackLight/FB_StackLights.TcPOU)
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

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_StackLights | m_Main | Method | Main method of the FB |
| FB_StackLights | p_itfConfig | Property |  |
| FB_Base | p_sInstancePath | Property |  |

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
