
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_PushButtonLight_Config (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/IO/PushButtonLight/_Config/FB_PushButtonLight_Config.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/IO/PushButtonLight/_Config/FB_PushButtonLight_Config.TcPOU)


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

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| FB_PushButtonLight_Config | p_itfLight | Property |  |
| FB_PushButtonLight_Config | p_itfPushButton | Property |  |
| FB_Base | m_Main | Method | Main method of the FB |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [FB_BaseExt_Config](FB_BaseExt_Config-%28POU%29-GBL)
### Interfaces/Implements

- Implements: `ITF_PushButtonLight_Config`


## Methods

<details>
<summary><strong>m_Main <em>(inherited from FB_Base)</em></strong></summary>

Main method of the FB

</details>

