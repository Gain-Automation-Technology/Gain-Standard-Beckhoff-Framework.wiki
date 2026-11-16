
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/AddOn/CM_AddOnBase.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/AddOn/CM_AddOnBase.TcPOU)


# CM_AddOnBase (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class CM_AddOnBase {
        +p_sInstancePath : T_MaxString [FB_Base]
        +FB_init() : BOOL
        +m_SetHost() : BOOL
        +m_Main() [FB_Base]
    }

    class FB_Base {
    }

    CM_AddOnBase --|> FB_Base : extends

    class ITF_CM_AddOn {
        <<interface>>
    }

    CM_AddOnBase ..|> ITF_CM_AddOn : implements
```












## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>FB_init</strong> → BOOL</summary>

Module initialization, set initial data, set interface connection to base CM.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `bInitRetains` | `BOOL` | INPUT | if TRUE, the retain variables are initialized (warm start / cold start) |
| `bInCopyCode` | `BOOL` | INPUT | if TRUE, the instance afterwards gets moved into the copy code (online change) |
| `i_itfCM_Host` | `ITF_CM_Base` | INPUT | Interface to the host control module |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_SetHost</strong> → BOOL</summary>

Method to set the host control module of the addon
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfCM_Host` | `ITF_CM_Base` | INPUT | Interface to the host control module |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_Main <em>(inherited from <a href="FB_Base-%28POU%29-GSBF_Common">FB_Base</a>)</em></strong></summary>

Main method of the FB
</details>
