

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL_HMI-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL_HMI Library</a>
	<a href="POUs-GBL_HMI.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL_HMI)</a>
</div>

# FB_HmiLed (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL_HMI](GBL_HMI-library)

Source: [GBL_HMI/POUs/5_Auxiliary/HMI/Hmi_Led/FB_HmiLed.TcPOU](GBL_HMI/POUs/5_Auxiliary/HMI/Hmi_Led/FB_HmiLed.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Inputs](#inputs)- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class FB_HmiLed {
        +m_Main()
        +i_bEnable : BOOL
        +i_bInvisible : BOOL
        +i_eLedColor : E_Hmi_Color
    }

    class FB_Base {
    }

    FB_HmiLed --|> FB_Base : extends
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_HmiLed | m_Main | Method | Main method of the FB. |

## Relationships

### Inheritance/Extension

- Extends: `FB_Base`
## Inputs

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `i_bEnable` | `BOOL` | `TRUE` | enable the state of the LED	(grayed-out) |
| `i_bInvisible` | `BOOL` | `` | make the led invisible on the HMI |
| `i_eLedColor` | [E_Hmi_Color](E_Hmi_Color-%28DUT%29-GBL_HMI) | `` | Color to be displayed on the HMI |




## Methods

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB.
</details>
