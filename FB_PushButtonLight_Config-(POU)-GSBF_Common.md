
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/IO/PushButtonLight/_Config/FB_PushButtonLight_Config.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/IO/PushButtonLight/_Config/FB_PushButtonLight_Config.TcPOU)

# FB_PushButtonLight_Config (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Locals](#locals)
## Class Diagram

```mermaid
classDiagram
    class FB_PushButtonLight_Config {
        +m_Main() : FB_Base
        +p_itfLight
        +p_itfPushButton
        +p_sInstancePath : FB_Base
        +s_itfPushButton : ITF_DigitalInput_Config
        +s_itfLIght : ITF_Light_Config
    }

    class FB_BaseExt_Config {
    }

    FB_PushButtonLight_Config --|> FB_BaseExt_Config : extends

    class ITF_PushButtonLight_Config {
        <<interface>>
    }

    FB_PushButtonLight_Config ..|> ITF_PushButtonLight_Config : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GSBF_Common) | Main method of the FB |
| [p_itfLight](ITF_Light_Config-%28ITF%29-GSBF_Common) | Property | ITF_Light_Config | FB_PushButtonLight_Config | Get/Set configuration |
| [p_itfPushButton](ITF_DigitalInput_Config-%28ITF%29-GSBF_Common) | Property | ITF_DigitalInput_Config | FB_PushButtonLight_Config | Get/Set configuration |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GSBF_Common) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt_Config](FB_BaseExt_Config-%28POU%29-GSBF_Common)



## Locals

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s_itfPushButton` | [ITF_DigitalInput_Config](ITF_DigitalInput_Config-%28ITF%29-GSBF_Common) | Config for digital input push button |
| `s_itfLIght` | [ITF_Light_Config](ITF_Light_Config-%28ITF%29-GSBF_Common) | Config for light output |


## Properties

| Name | Type | DataType | Description |
| ---- | ---- | ---------- | ----------- |
| `p_itfLight` | `ITF_Light_Config` | FB_PushButtonLight_Config | Get/Set configuration |
| `p_itfPushButton` | `ITF_DigitalInput_Config` | FB_PushButtonLight_Config | Get/Set configuration |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
