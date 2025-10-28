

<div style="display: flex; gap: 12px; margin-bottom: 18px; flex-wrap: wrap;">
	<a href="GBL-library" style="background: #667eea; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">⬅️ Back to GBL Library</a>
	<a href="POUs-GBL.md" style="background: #764ba2; color: white; padding: 8px 18px; border-radius: 6px; text-decoration: none; font-weight: bold;">POUs (GBL)</a>
</div>

# CM_Encoder (FUNCTION_BLOCK)

[Home](Home) · [POUs](POUs) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motion/CM_Encoder/CM_Encoder.TcPOU](GBL/POUs/4_Control_Modules/Motion/CM_Encoder/CM_Encoder.TcPOU)
## Contents

- [Class Diagram](#class-diagram)
- [Total Members Overview](#total-members-overview)
- [Methods](#methods)
## Class Diagram

```mermaid
classDiagram
    class CM_Encoder {
        +m_AddAddOn() : CM_Encoder_Base
        +m_CalculateBiasOffset() : CM_Encoder_Base
        +m_FastTask() : CM_Encoder_Base
        +m_Main() : CM_Encoder_Base
        +m_NCReadParam() : CM_Encoder_Base
        +m_NCWriteBoolParam() : CM_Encoder_Base
        +m_NCWriteParam() : CM_Encoder_Base
        +m_ResetCalibration() : CM_Encoder_Base
        +m_SetHomed() : CM_Encoder_Base
        +m_SetPosition() : CM_Encoder_Base
        +m_SetServoCommandError() : CM_Encoder_Base
        +m_UpdateAxisState() : CM_Encoder_Base
        +m_WritePositionBias() : CM_Encoder_Base
        +m_AddHmi() : FB_CM_Base
        +p_itfAlarms
        +p_itfConfig
        +p_itfHardware
        +p_itfStatistics
        +p_anActiveCamTables : CM_Encoder_Base
        +p_astCamtableState : CM_Encoder_Base
        +p_bStaHomed : CM_Encoder_Base
        +p_bStaReady : CM_Encoder_Base
        +p_fStaActAcc : CM_Encoder_Base
        +p_fStaActPos : CM_Encoder_Base
        +p_fStaActSpeed : CM_Encoder_Base
        +p_fStaActTorque : CM_Encoder_Base
        +p_fStaModuloActPos : CM_Encoder_Base
        +p_nStaModuloActTurns : CM_Encoder_Base
        +p_nStaNCErrorCode : CM_Encoder_Base
        +p_pIQAxis : CM_Encoder_Base
        +p_rstAxisParameterSet : CM_Encoder_Base
        +p_rstAxisRef : CM_Encoder_Base
        +p_rstAxisStatus : CM_Encoder_Base
        +p_stNcToPlc : CM_Encoder_Base
        +p_bAlwManualCtrl : FB_CM_Base
        +p_bStaEnable : FB_CM_Base
        +p_eAlarmState : FB_CM_Base
        +p_itfAlarmCollector : FB_CM_Base
        +p_sInstancePath : FB_Base
    }

    class CM_Encoder_Base {
    }

    CM_Encoder --|> CM_Encoder_Base : extends

    class ITF_CM_Encoder {
        <<interface>>
    }

    CM_Encoder ..|> ITF_CM_Encoder : implements
```


## Total Members Overview

| Inherited from | Name | Type | Description |
|---------------|------|------|-------------|
| CM_Encoder | p_itfAlarms | Property |  |
| CM_Encoder | p_itfConfig | Property |  |
| CM_Encoder | p_itfHardware | Property |  |
| CM_Encoder | p_itfStatistics | Property |  |
| CM_Encoder_Base | m_AddAddOn | Method | Add AddOn (I_CM_ServoAddOn) |
| CM_Encoder_Base | m_CalculateBiasOffset | Method | Calibrate the axis  Returns TRUE when calculation is ready. |
| CM_Encoder_Base | m_FastTask | Method | Call all the fast task function blocks inside this method.  Returns TRUE when method is called |
| CM_Encoder_Base | m_Main | Method | Main method of the Control Module |
| CM_Encoder_Base | m_NCReadParam | Method | Reads the parameter indicated by the parameter number. Uses the Beckhoff library function MC_ReadParameter Returns TRUE when parameter is read. |
| CM_Encoder_Base | m_NCWriteBoolParam | Method | Writes the value given as input to the BOOL-parameter indicated by the parameter number. Uses the Beckhoff library function MC_WriteBoolParameter Returns TRUE when BOOL parameter is written. |
| CM_Encoder_Base | m_NCWriteParam | Method | Writes the value given as input to the parameter indicated by the parameter number. Uses the Beckhoff library function MC_WriteParameter Returns TRUE when parameter is written. |
| CM_Encoder_Base | m_ResetCalibration | Method | Reset the reference without performing any motion or changing the position. Uses the Beckhoff library function MC_Home Returns TRUE when calibration/reference is reset. |
| CM_Encoder_Base | m_SetHomed | Method | Set the reference without performing any motion or changing position. Uses the Beckhoff library function MC_Home  Returns TRUE if reference is set. |
| CM_Encoder_Base | m_SetPosition | Method | Set the actual Position with i_fPosition. Uses the Beckhoff library function MC_SetPosition Returns TRUE if actual position is set with i_fPosition |
| CM_Encoder_Base | m_SetServoCommandError | Method | Set Servo Command Error with i_sValue as Error value |
| CM_Encoder_Base | m_UpdateAxisState | Method | Update the axis state. |
| CM_Encoder_Base | m_WritePositionBias | Method | Write position bias.  Uses the Beckhoff library function MC_Home. Write the bias (&#39;AxisEncoderOffset&#39;) from &#39;i_stConfig.fSetReferencePos)&#39; to the axis.  Returns TRUE if servo is referenced AND ready to move. |
| FB_CM_Base | m_AddHmi | Method | Method to add HMI. Returns TRUE if HMI is added. |
| CM_Encoder_Base | p_anActiveCamTables | Property |  |
| CM_Encoder_Base | p_astCamtableState | Property |  |
| CM_Encoder_Base | p_bStaHomed | Property |  |
| CM_Encoder_Base | p_bStaReady | Property |  |
| CM_Encoder_Base | p_fStaActAcc | Property |  |
| CM_Encoder_Base | p_fStaActPos | Property |  |
| CM_Encoder_Base | p_fStaActSpeed | Property |  |
| CM_Encoder_Base | p_fStaActTorque | Property |  |
| CM_Encoder_Base | p_fStaModuloActPos | Property |  |
| CM_Encoder_Base | p_nStaModuloActTurns | Property |  |
| CM_Encoder_Base | p_nStaNCErrorCode | Property |  |
| CM_Encoder_Base | p_pIQAxis | Property |  |
| CM_Encoder_Base | p_rstAxisParameterSet | Property |  |
| CM_Encoder_Base | p_rstAxisRef | Property |  |
| CM_Encoder_Base | p_rstAxisStatus | Property |  |
| CM_Encoder_Base | p_stNcToPlc | Property |  |
| FB_CM_Base | p_bAlwManualCtrl | Property |  |
| FB_CM_Base | p_bStaEnable | Property |  |
| FB_CM_Base | p_eAlarmState | Property |  |
| FB_CM_Base | p_itfAlarmCollector | Property |  |
| FB_Base | p_sInstancePath | Property |  |

## Relationships

### Inheritance/Extension

- Extends: [CM_Encoder_Base](CM_Encoder_Base-%28POU%29-GBL)




## Methods

<details>
<summary><strong>m_AddAddOn <em>(inherited from CM_Encoder_Base)</em></strong></summary>

Add AddOn (I_CM_ServoAddOn)
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAddOn` | `ITF_CM_ServoAddOn` | INPUT |  |
</details>
<details>
<summary><strong>m_CalculateBiasOffset <em>(inherited from CM_Encoder_Base)</em></strong></summary>

Calibrate the axis 
Returns TRUE when calculation is ready.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `q_fStaBiasOffset` | `LREAL` | OUTPUT |  |
</details>
<details>
<summary><strong>m_FastTask <em>(inherited from CM_Encoder_Base)</em></strong></summary>

Call all the fast task function blocks inside this method. 
Returns TRUE when method is called
</details>
<details>
<summary><strong>m_Main <em>(inherited from CM_Encoder_Base)</em></strong></summary>

Main method of the Control Module
</details>
<details>
<summary><strong>m_NCReadParam <em>(inherited from CM_Encoder_Base)</em></strong></summary>

Reads the parameter indicated by the parameter number.
Uses the Beckhoff library function MC_ReadParameter
Returns TRUE when parameter is read.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_nParameterNumber` | `INT` | INPUT |  |
| `q_fValue` | `LREAL` | OUTPUT |  |
| `q_bError` | `BOOL` | OUTPUT |  |
</details>
<details>
<summary><strong>m_NCWriteBoolParam <em>(inherited from CM_Encoder_Base)</em></strong></summary>

Writes the value given as input to the BOOL-parameter indicated by the parameter number.
Uses the Beckhoff library function MC_WriteBoolParameter
Returns TRUE when BOOL parameter is written.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_nParameterNumber` | `INT` | INPUT |  |
| `i_bParaBoolValue` | `BOOL` | INPUT |  |
| `q_bError` | `BOOL` | OUTPUT |  |
</details>
<details>
<summary><strong>m_NCWriteParam <em>(inherited from CM_Encoder_Base)</em></strong></summary>

Writes the value given as input to the parameter indicated by the parameter number.
Uses the Beckhoff library function MC_WriteParameter
Returns TRUE when parameter is written.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_nParameterNumber` | `INT` | INPUT |  |
| `i_nParaLRealValue` | `LREAL` | INPUT |  |
| `q_bError` | `BOOL` | OUTPUT |  |
</details>
<details>
<summary><strong>m_ResetCalibration <em>(inherited from CM_Encoder_Base)</em></strong></summary>

Reset the reference without performing any motion or changing the position.
Uses the Beckhoff library function MC_Home
Returns TRUE when calibration/reference is reset.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
</details>
<details>
<summary><strong>m_SetHomed <em>(inherited from CM_Encoder_Base)</em></strong></summary>

Set the reference without performing any motion or changing position.
Uses the Beckhoff library function MC_Home
 Returns TRUE if reference is set.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
</details>
<details>
<summary><strong>m_SetPosition <em>(inherited from CM_Encoder_Base)</em></strong></summary>

Set the actual Position with i_fPosition.
Uses the Beckhoff library function MC_SetPosition
Returns TRUE if actual position is set with i_fPosition
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_fPosition` | `LREAL` | INPUT |  |
| `i_bMode` | `BOOL` | INPUT |  |
</details>
<details>
<summary><strong>m_SetServoCommandError <em>(inherited from CM_Encoder_Base)</em></strong></summary>

Set Servo Command Error with i_sValue as Error value
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_sValue` | `STRING` | INPUT |  |
</details>
<details>
<summary><strong>m_UpdateAxisState <em>(inherited from CM_Encoder_Base)</em></strong></summary>

Update the axis state.
</details>
<details>
<summary><strong>m_WritePositionBias <em>(inherited from CM_Encoder_Base)</em></strong></summary>

Write position bias. 
Uses the Beckhoff library function MC_Home.
Write the bias (&#39;AxisEncoderOffset&#39;) from &#39;i_stConfig.fSetReferencePos)&#39; to the axis.

Returns TRUE if servo is referenced AND ready to move.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT |  |
| `i_bForceReference` | `BOOL` | INPUT |  |
</details>
<details>
<summary><strong>m_AddHmi <em>(inherited from FB_CM_Base)</em></strong></summary>

Method to add HMI.
Returns TRUE if HMI is added.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfHmi` | `ITF_Hmi_Base` | INPUT |  |
</details>
