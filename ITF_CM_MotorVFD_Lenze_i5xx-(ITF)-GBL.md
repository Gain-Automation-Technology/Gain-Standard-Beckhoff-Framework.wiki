
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

# ITF_CM_MotorVFD_Lenze_i5xx (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/ITF_CM_MotorVFD_Lenze_i5xx.TcIO](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/ITF_CM_MotorVFD_Lenze_i5xx.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_MotorVFD_Lenze_i5xx {
        <<interface>>
        +p_bStaReady : BOOL
        +p_itfConfig : ITF_CM_MotorVFD_Lenze_i5xx_Config
        +p_itfStatistics : ITF_CM_MotorVFD_Lenze_i5xx_Statistics
        +m_ReadParameters() BOOL
        +m_WriteParameters() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_MotorVFD_Lenze_i5xx interfaceClass
```

## Methods

<details>
<summary><strong>m_ReadParameters</strong> → BOOL</summary>

Get parameters

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_WriteParameters</strong> → BOOL</summary>

Method to Load all configured servicedata parameters to the inverter and give the command to store them.
items will be retrieved from stServiceData.astParameter[x].rLocalPar

#### Returns
**BOOL**
</details>

## Properties

<details>
<summary><strong>p_bStaReady</strong> : BOOL</summary>

Get a BOOLEAN indicating whether the motor is ready or not

```st
PROPERTY p_bStaReady : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfConfig</strong> : <a href="ITF_CM_MotorVFD_Lenze_i5xx_Config-%28ITF%29-GBL">ITF_CM_MotorVFD_Lenze_i5xx_Config</a></summary>

Gets the interface to the configuration

```st
PROPERTY p_itfConfig : ITF_CM_MotorVFD_Lenze_i5xx_Config
```

**Access:** Read

</details>

<details>
<summary><strong>p_itfStatistics</strong> : <a href="ITF_CM_MotorVFD_Lenze_i5xx_Statistics-%28ITF%29-GBL">ITF_CM_MotorVFD_Lenze_i5xx_Statistics</a></summary>

Gets the interface to the Statistics

```st
PROPERTY p_itfStatistics : ITF_CM_MotorVFD_Lenze_i5xx_Statistics
```

**Access:** Read

</details>

