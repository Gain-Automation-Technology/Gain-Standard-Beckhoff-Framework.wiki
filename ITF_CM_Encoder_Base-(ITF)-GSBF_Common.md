
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_Encoder_Base (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_DUTs/ITF_CM_Encoder_Base.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_DUTs/ITF_CM_Encoder_Base.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Methods](#methods)
- [Properties](#properties)

## Class Diagram

```mermaid
classDiagram
    class ITF_CM_Encoder_Base {
        <<interface>>
        +p_bAlwManualCtrl : BOOL
        +p_bStaHomed : BOOL
        +p_bStaReady : BOOL
        +p_fStaActAcc : LREAL
        +p_fStaActPos : LREAL
        +p_fStaActSpeed : LREAL
        +p_fStaActTorque : LREAL
        +p_fStaModuloActPos : LREAL
        +p_nStaModuloActTurns : DINT
        +p_nStaNCErrorCode : UDINT
        +p_pIQAxis : POINTER TO AXIS_REF
        +p_rstAxisParameterSet : REFERENCE TO ST_AxisParameterSet
        +p_rstAxisRef : REFERENCE TO AXIS_REF
        +p_rstAxisStatus : REFERENCE TO ST_AxisStatus
        +p_stNcToPlc : NCTOPLC_AXIS_REF
        +m_AddAddOn()
        +m_CalculateBiasOffset() BOOL
        +m_NCReadParam() BOOL
        +m_NCWriteBoolParam() BOOL
        +m_NCWriteParam() BOOL
        +m_ResetCalibration() BOOL
        +m_SetHomed() BOOL
        +m_SetPosition() BOOL
        +m_SetServoCommandError()
        +m_UpdateAxisState()
        +m_WritePositionBias() BOOL
    }

    %% Styling
    classDef interfaceClass fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,stroke-dasharray: 5 5
    class ITF_CM_Encoder_Base:::interfaceClass
```

## Methods

<details>
<summary><strong>m_AddAddOn</strong></summary>

Add AddOn (I_CM_ServoAddOn)

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAddOn` | [ITF_CM_ServoAddOn](ITF_CM_ServoAddOn-%28ITF%29-GSBF_Common) | INPUT | Interface I_CM_ServoAddOn |

</details>

<details>
<summary><strong>m_CalculateBiasOffset</strong> → BOOL</summary>

Calibrate the axis

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `q_fStaBiasOffset` | `LREAL` | OUTPUT |  |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_NCReadParam</strong> → BOOL</summary>

Reads the parameter indicated by the parameter number

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_nParameterNumber` | `INT` | INPUT | Parameter number to read |
| `q_fValue` | `LREAL` | OUTPUT | Readed parameter value |
| `q_bError` | `BOOL` | OUTPUT | Reading error |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_NCWriteBoolParam</strong> → BOOL</summary>

Writes the value given as input to the BOOL-parameter indicated by the parameter number

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_nParameterNumber` | `INT` | INPUT | Parameter number to write |
| `i_bParaBoolValue` | `BOOL` | INPUT | Value to write |
| `q_bError` | `BOOL` | OUTPUT | Writing error |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_NCWriteParam</strong> → BOOL</summary>

Writes the value given as input to the parameter indicated by the parameter number

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_nParameterNumber` | `INT` | INPUT | Parameter number to write |
| `i_nParaLRealValue` | `LREAL` | INPUT | Value to write |
| `q_bError` | `BOOL` | OUTPUT | Writing error |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_ResetCalibration</strong> → BOOL</summary>

Reset the reference

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_SetHomed</strong> → BOOL</summary>

Set the reference

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_SetPosition</strong> → BOOL</summary>

Set the actual Position with i_fPosition

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_fPosition` | `LREAL` | INPUT | New actual position |
| `i_bMode` | `BOOL` | INPUT | Relative =True, Absolute = False(Default) |

#### Returns
**BOOL**
</details>

<details>
<summary><strong>m_SetServoCommandError</strong></summary>

Auto-generated description for SetServoCommandError.

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sMessage` | `STRING` | INPUT | Error Value |

</details>

<details>
<summary><strong>m_UpdateAxisState</strong></summary>

Update the axis state.

</details>

<details>
<summary><strong>m_WritePositionBias</strong> → BOOL</summary>

Auto-generated description for WritePositionBias (returns BOOL).

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_bForceReference` | `BOOL` | INPUT | Do allways a reference also when the axis is already referenced |

#### Returns
**BOOL** - s BOOL).
</details>

## Properties

<details>
<summary><strong>p_bAlwManualCtrl</strong> : BOOL</summary>

Get i_bAlwManualCtrl

```st
PROPERTY p_bAlwManualCtrl : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaHomed</strong> : BOOL</summary>

Get the status of the axis reference. TRUE = Axis is referenced, FALSE = Axis is not referenced.

```st
PROPERTY p_bStaHomed : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_bStaReady</strong> : BOOL</summary>

Get status servo is ready to move

```st
PROPERTY p_bStaReady : BOOL
```

**Access:** Read

</details>

<details>
<summary><strong>p_fStaActAcc</strong> : LREAL</summary>

Get actual acceleration

```st
PROPERTY p_fStaActAcc : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_fStaActPos</strong> : LREAL</summary>

Get actual position

```st
PROPERTY p_fStaActPos : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_fStaActSpeed</strong> : LREAL</summary>

Get actual velocity

```st
PROPERTY p_fStaActSpeed : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_fStaActTorque</strong> : LREAL</summary>

Get fActualTorque

```st
PROPERTY p_fStaActTorque : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_fStaModuloActPos</strong> : LREAL</summary>

Get actual position modulo

```st
PROPERTY p_fStaModuloActPos : LREAL
```

**Access:** Read

</details>

<details>
<summary><strong>p_nStaModuloActTurns</strong> : DINT</summary>

Get turns modulo

```st
PROPERTY p_nStaModuloActTurns : DINT
```

**Access:** Read

</details>

<details>
<summary><strong>p_nStaNCErrorCode</strong> : UDINT</summary>

Get s_nNCError

```st
PROPERTY p_nStaNCErrorCode : UDINT
```

**Access:** Read

</details>

<details>
<summary><strong>p_pIQAxis</strong> : POINTER TO AXIS_REF</summary>

```st
PROPERTY p_pIQAxis : POINTER TO AXIS_REF
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstAxisParameterSet</strong> : REFERENCE TO ST_AxisParameterSet</summary>

Get reference of s_stParameterSet

```st
PROPERTY p_rstAxisParameterSet : REFERENCE TO ST_AxisParameterSet
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstAxisRef</strong> : REFERENCE TO AXIS_REF</summary>

Get reference of IQ_Axis

```st
PROPERTY p_rstAxisRef : REFERENCE TO AXIS_REF
```

**Access:** Read

</details>

<details>
<summary><strong>p_rstAxisStatus</strong> : REFERENCE TO ST_AxisStatus</summary>

Get reference of IQ_Axis.Status

```st
PROPERTY p_rstAxisStatus : REFERENCE TO ST_AxisStatus
```

**Access:** Read

</details>

<details>
<summary><strong>p_stNcToPlc</strong> : NCTOPLC_AXIS_REF</summary>

Get values of NCTOPLC

```st
PROPERTY p_stNcToPlc : NCTOPLC_AXIS_REF
```

**Access:** Read

</details>

