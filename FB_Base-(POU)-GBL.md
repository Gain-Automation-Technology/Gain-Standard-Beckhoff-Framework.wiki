
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# FB_Base (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/5_Auxiliary/Base/FB_Base.TcPOU](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/5_Auxiliary/Base/FB_Base.TcPOU)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class FB_Base {
        +m_Main()
        +p_sInstancePath
    }

    class ITF_Base {
        <<interface>>
    }

    FB_Base ..|> ITF_Base : implements
```

## Relationships

### Inheritance/Extension

- Extends: —

### Interfaces/Implements

- Implements: `ITF_Base`


## Methods

<details>
<summary><strong>_m_CheckInitialization</strong></summary>

Check initialization

</details>

<details>
<summary><strong>_m_Init</strong></summary>

Initialization, set initial data.

</details>

<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB

</details>

## Properties

<details>
<summary><strong>p_sInstancePath</strong></summary>

```st
PROPERTY p_sInstancePath : = &#39;call&#39;}
```

</details>

