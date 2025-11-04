
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/StackLight/_Config/FB_StackLight_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/StackLight/_Config/FB_StackLight_Config.TcPOU)

# FB_StackLight_Config (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)

## Class Diagram

```mermaid
classDiagram
    class FB_StackLight_Config {
        +m_Main() : FB_Base
        +p_itfDoHorn
        +p_itfDoStackLight_Blue
        +p_itfDoStackLight_Green
        +p_itfDoStackLight_Orange
        +p_itfDoStackLight_Red
        +p_itfDoStackLight_White
        +p_tmStackLight_FlashTime
        +p_sInstancePath : FB_Base
        +s_itfDoStackLight_Red : ITF_DigitalOutput_Config
        +s_itfDoStackLight_Orange : ITF_DigitalOutput_Config
        +s_itfDoStackLight_Blue : ITF_DigitalOutput_Config
        +s_itfDoStackLight_Green : ITF_DigitalOutput_Config
        +s_itfDoStackLight_White : ITF_DigitalOutput_Config
        +s_itfDoHorn : ITF_DigitalOutput_Config
        +s_tmStackLight_FlashTime : TIME
    }

    class FB_BaseExt_Config {
    }

    FB_StackLight_Config --|> FB_BaseExt_Config : extends

    class ITF_StackLight_Config {
        <<interface>>
    }

    FB_StackLight_Config ..|> ITF_StackLight_Config : implements
```


## Total Members Overview

| Name | Type | DataType | Inherited from | Description |
|------|------|----------|---------------|-------------|
| m_Main | Method |  | [FB_Base](FB_Base-%28POU%29-GBL) | Main method of the FB |
| [p_itfDoHorn](ITF_DigitalOutput_Config-%28ITF%29-GBL) | Property | ITF_DigitalOutput_Config | FB_StackLight_Config | Get/Set configuration |
| [p_itfDoStackLight_Blue](ITF_DigitalOutput_Config-%28ITF%29-GBL) | Property | ITF_DigitalOutput_Config | FB_StackLight_Config | Get/Set configuration |
| [p_itfDoStackLight_Green](ITF_DigitalOutput_Config-%28ITF%29-GBL) | Property | ITF_DigitalOutput_Config | FB_StackLight_Config | Get/Set configuration |
| [p_itfDoStackLight_Orange](ITF_DigitalOutput_Config-%28ITF%29-GBL) | Property | ITF_DigitalOutput_Config | FB_StackLight_Config | Get/Set configuration |
| [p_itfDoStackLight_Red](ITF_DigitalOutput_Config-%28ITF%29-GBL) | Property | ITF_DigitalOutput_Config | FB_StackLight_Config | Get/Set configuration |
| [p_itfDoStackLight_White](ITF_DigitalOutput_Config-%28ITF%29-GBL) | Property | ITF_DigitalOutput_Config | FB_StackLight_Config | Get/Set configuration |
| p_sInstancePath | Property | T_MaxString | [FB_Base](FB_Base-%28POU%29-GBL) |  |
| p_tmStackLight_FlashTime | Property | TIME | FB_StackLight_Config | Get/Set configuration |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt_Config](FB_BaseExt_Config-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GBL">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
