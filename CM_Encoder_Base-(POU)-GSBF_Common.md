[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/POUs/4_Control_Modules/Motion/CM_Encoder_Base/CM_Encoder_Base.TcPOU)


# CM_Encoder_Base (FUNCTION_BLOCK)



## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Properties](#properties)
- [Methods](#methods)

This control module can be used for encoders.<br> The control module takes i_stConfig (REFERENCE TO ST_CM_Servo_Config) as input.<br>Here the configuration of the encoder can be set (Reference, alarms, axis type, whether the motor has a broke or not, etc)<br>As output it gives the status of the servo (ready or not ready), the actual position, actual speed, actual acceleration, etc.<br>This control module also gives the possibility to Read/Write certain parameters, to set or reset the reference, to calibrate the axis, etc.

## Class Diagram
```mermaid
classDiagram
    class CM_Encoder_Base {
        +i_bReqEnable : BOOL [FB_CM_Base]
        +i_bReqReset : BOOL [FB_CM_Base]
        +i_bReqSimulation : BOOL [FB_CM_Base]
        +i_itfAlarmCollector_Parent : ITF_AlarmCollector [FB_CM_Base]
        +p_anActiveCamTables : ARRAY [0..7] OF UINT
        +p_astCamtableState : ARRAY[0..7] OF NCTOPLC_AXIS_REF_CAMCOUPLINGSTATE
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
        +p_aitfAddOns : ARRAY[1..10] OF ITF_CM_AddOn [FB_CM_Base]
        +p_bReqEnable : BOOL [FB_CM_Base]
        +p_bReqReset : BOOL [FB_CM_Base]
        +p_bReqSimulation : BOOL [FB_CM_Base]
        +p_eAlarmState : E_Alarm_Severity [FB_CM_Base]
        +p_itfAlarmCollector : ITF_AlarmCollector [FB_CM_Base]
        +p_itfAlarmCollector_Parent : ITF_AlarmCollector [FB_CM_Base]
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_CalculateBiasOffset() : BOOL
        +m_FastTask() : BOOL
        +m_Main()
        +m_NCReadParam() : BOOL
        +m_NCWriteBoolParam() : BOOL
        +m_NCWriteParam() : BOOL
        +m_ResetCalibration() : BOOL
        +m_SetHomed() : BOOL
        +m_SetPosition() : BOOL
        +m_SetServoCommandError()
        +m_UpdateAxisState()
        +m_WritePositionBias() : BOOL
        +m_AddAddOn() [FB_CM_Base]
    }

    class FB_CM_Base {
    }

    CM_Encoder_Base --|> FB_CM_Base : extends

    class ITF_CM_Encoder_Base {
        <<interface>>
    }

    CM_Encoder_Base ..|> ITF_CM_Encoder_Base : implements
```

## Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bReqEnable` | `BOOL` | FB_CM_Base | Request to enable the module. When not enabled then all actions and alarms are disabled. |
| `i_bReqReset` | `BOOL` | FB_CM_Base | Request reset of all alarms. |
| `i_bReqSimulation` | `BOOL` | FB_CM_Base | Request simulation, no hardware used/needed |
| `i_itfAlarmCollector_Parent` | `ITF_AlarmCollector` | FB_CM_Base | Interface of the parent alarm collector |











## Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_anActiveCamTables` | `ARRAY [0..7] OF UINT` |  | // Active cam tables |
| `p_astCamtableState` | `ARRAY[0..7] OF NCTOPLC_AXIS_REF_CAMCOUPLINGSTATE` |  | Couple state of each active cam table |
| `p_bStaHomed` | `BOOL` |  | Get the status of the axis reference. TRUE = Axis is referenced, FALSE = Axis is not referenced. |
| `p_bStaReady` | `BOOL` |  | Get status servo is ready to move |
| `p_fStaActAcc` | `LREAL` |  | Get actual acceleration |
| `p_fStaActPos` | `LREAL` |  | Get actual position |
| `p_fStaActSpeed` | `LREAL` |  | Get actual velocity |
| `p_fStaActTorque` | `LREAL` |  | Get fActualTorque |
| `p_fStaModuloActPos` | `LREAL` |  | Get actual position modulo |
| `p_nStaModuloActTurns` | `DINT` |  | Get turns modulo |
| `p_nStaNCErrorCode` | `UDINT` |  | Get s_nNCError |
| `p_pIQAxis` | `POINTER TO AXIS_REF` |  | Get pointer to IQ_Axis. |
| `p_rstAxisParameterSet` | `REFERENCE TO ST_AxisParameterSet` |  | Get reference of s_stParameterSet |
| `p_rstAxisRef` | `REFERENCE TO AXIS_REF` |  | Get reference of IQ_Axis |
| `p_rstAxisStatus` | `REFERENCE TO ST_AxisStatus` |  | Get reference of IQ_Axis.Status |
| `p_stNcToPlc` | `NCTOPLC_AXIS_REF` |  | Get values of NCTOPLC |
| `p_aitfAddOns` | `ARRAY[1..10] OF ITF_CM_AddOn` | FB_CM_Base | Get all addons |
| `p_bReqEnable` | `BOOL` | FB_CM_Base | Get 'Enabled' status. |
| `p_bReqReset` | `BOOL` | FB_CM_Base | Request reset of all alarms. |
| `p_bReqSimulation` | `BOOL` | FB_CM_Base | Simulation active status. |
| `p_eAlarmState` | `E_Alarm_Severity` | FB_CM_Base | Highest active alarm state |
| `p_itfAlarmCollector` | `ITF_AlarmCollector` | FB_CM_Base | Status of the Alarm Collector |
| `p_itfAlarmCollector_Parent` | `ITF_AlarmCollector` | FB_CM_Base | Status of the Alarm Collector |
| `p_sInstancePath` | `T_MaxString` | FB_Base | Instance path of this FB. |

## Methods
<details>
<summary><strong>m_CalculateBiasOffset</strong> → BOOL</summary>

Calibrate the axis <br>Returns TRUE when calculation is ready.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `q_fStaBiasOffset` | `LREAL` | OUTPUT | Status bias offset |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_FastTask</strong> → BOOL</summary>

Call all the fast task function blocks inside this method. <br>Returns TRUE when method is called
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the Control Module
</details>
<details>
<summary><strong>m_NCReadParam</strong> → BOOL</summary>

Reads the parameter indicated by the parameter number.<br>Uses the Beckhoff library function MC_ReadParameter<br>Returns TRUE when parameter is read.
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

Writes the value given as input to the BOOL-parameter indicated by the parameter number.<br>Uses the Beckhoff library function MC_WriteBoolParameter<br>Returns TRUE when BOOL parameter is written.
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

Writes the value given as input to the parameter indicated by the parameter number.<br>Uses the Beckhoff library function MC_WriteParameter<br>Returns TRUE when parameter is written.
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

Reset the reference without performing any motion or changing the position.<br>Uses the Beckhoff library function MC_Home<br>Returns TRUE when calibration/reference is reset.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_SetHomed</strong> → BOOL</summary>

Set the reference without performing any motion or changing position.<br>Uses the Beckhoff library function MC_Home<br> Returns TRUE if reference is set.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_SetPosition</strong> → BOOL</summary>

Set the actual Position with i_fPosition.<br>Uses the Beckhoff library function MC_SetPosition<br>Returns TRUE if actual position is set with i_fPosition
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

Write position bias. <br>Uses the Beckhoff library function MC_Home.<br>Write the bias ('AxisEncoderOffset') from 'i_stConfig.fSetReferencePos)' to the axis.<br><br>Returns TRUE if servo is referenced AND ready to move.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_bCmdExecute` | `BOOL` | INPUT | Re-start sequencer, one cycle high |
| `i_bForceReference` | `BOOL` | INPUT | Do allways a reference also when the axis is already referenced |
#### Returns
**BOOL**
</details>
<details>
<summary><strong>m_AddAddOn <em>(inherited from <a href="FB_CM_Base-%28POU%29-GSBF_Common">FB_CM_Base</a>)</em></strong></summary>

Add AddOn (I_CM_ServoAddOn)
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfAddOn` | `ITF_CM_AddOn` | INPUT | Interface I_CM_AddOn |
</details>
