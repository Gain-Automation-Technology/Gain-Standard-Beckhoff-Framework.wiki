
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/PushButtonLight/_Config/FB_PushButtonLight_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/PushButtonLight/_Config/FB_PushButtonLight_Config.TcPOU)

# FB_PushButtonLight_Config (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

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
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GBL) | Main method of the FB |
| [p_itfLight](ITF_Light_Config-%28ITF%29-GBL) | Property | ITF_Light_Config | FB_PushButtonLight_Config | Get/Set configuration |
| [p_itfPushButton](ITF_DigitalInput_Config-%28ITF%29-GBL) | Property | ITF_DigitalInput_Config | FB_PushButtonLight_Config | Get/Set configuration |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt_Config](FB_BaseExt_Config-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GBL">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
