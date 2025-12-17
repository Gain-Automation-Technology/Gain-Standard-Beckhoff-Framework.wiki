
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

# ITF_CM_Encoder_Base (INTERFACE)

[Home](Home) · [Interfaces](Interfaces) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_DUTs/ITF_CM_Encoder_Base.TcIO](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/_DUTs/ITF_CM_Encoder_Base.TcIO)

## Contents

- [Class Diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)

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

## Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `p_bAlwManualCtrl` | `BOOL` | Get i_bAlwManualCtrl |
| `p_bStaHomed` | `BOOL` | Get the status of the axis reference. TRUE = Axis is referenced, FALSE = Axis is not referenced. |
| `p_bStaReady` | `BOOL` | Get status servo is ready to move |
| `p_fStaActAcc` | `LREAL` | Get actual acceleration |
| `p_fStaActPos` | `LREAL` | Get actual position |
| `p_fStaActSpeed` | `LREAL` | Get actual velocity |
| `p_fStaActTorque` | `LREAL` | Get fActualTorque |
| `p_fStaModuloActPos` | `LREAL` | Get actual position modulo |
| `p_nStaModuloActTurns` | `DINT` | Get turns modulo |
| `p_nStaNCErrorCode` | `UDINT` | Get s_nNCError |
| `p_pIQAxis` | `POINTER TO AXIS_REF` |  |
| `p_rstAxisParameterSet` | `REFERENCE TO ST_AxisParameterSet` | Get reference of s_stParameterSet |
| `p_rstAxisRef` | `REFERENCE TO AXIS_REF` | Get reference of IQ_Axis |
| `p_rstAxisStatus` | `REFERENCE TO ST_AxisStatus` | Get reference of IQ_Axis.Status |
| `p_stNcToPlc` | `NCTOPLC_AXIS_REF` | Get values of NCTOPLC |
## Methods

<details>
<summary><strong>m_AddAddOn</strong></summary>

Add AddOn (I_CM_ServoAddOn)

#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAddOn` | [ITF_CM_ServoAddOn](GSBF_Common/POUs/4_Control_Modules/Motion/CM_Servo_Base/_DUTs/ITF_CM_ServoAddOn) | INPUT | Interface I_CM_ServoAddOn |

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

