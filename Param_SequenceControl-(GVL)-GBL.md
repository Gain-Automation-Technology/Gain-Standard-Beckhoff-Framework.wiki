
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [GVLs](GVLs) · [GBL](GBL-library)

Source: [GBL/PARAMs/Param_SequenceControl.TcGVL](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/PARAMs/Param_SequenceControl.TcGVL)

# Param_SequenceControl (GVL)

## Parameter Structure

```mermaid
classDiagram
    class Param_SequenceControl {
        <<GVL Parameters>>
        INT c_nSeqIdle = 0
        INT c_nSeqStart = 1
        INT c_nSeqReady = -1
        INT c_nSeqError = -2
        INT c_nSeqNone = -32768
    }

    %% Styling
    classDef paramClass fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    class Param_SequenceControl paramClass
```

## Variables


| Name | Type | Init | Description | Used By |
| ---- | ---- | ---- | ----------- | ------- |
| `c_nSeqIdle` |`INT`| `0` | Sequence control value for IDLE state. Zero is highly recommended value. |E_MachineControlsManager_Seq_CtrlByStartStop, E_MachineControlsManager_Seq_CtrlByStartStopMode, E_CM_Servo_Seq_Base, E_CM_Servo_Seq_Home, E_CM_Servo_Seq_Main, E_CM_Servo_Seq_NCWriteBoolParam, E_CM_Servo_Seq_Reset, E_CM_Servo_Seq_WritePositionBias, E_CM_Encoder_SeqWriteEncoderSettings, E_CM_Encoder_SeqWriteBias, E_CM_MotorDol_AF_Seq_MoveToPos, E_CM_MotorVFD_Lenze_i5x_DriveInit, E_CM_MotorVFD_Lenze_i5x_DriveReset, E_CM_MotorVFD_Lenze_i5x_ReadParam, E_CM_MotorVFD_Lenze_i5x_WriteParam, E_FB_Logger_Seq_Logic, E_LogToFile_Seq_DeleteFiles, E_SeqBase|
| `c_nSeqStart` |`INT`| `1` | Sequence control value for START state. Only positive numbers allowed. |E_MachineControlsManager_Seq_CtrlByStartStop, E_MachineControlsManager_Seq_CtrlByStartStopMode, E_CM_Servo_Seq_Base, E_CM_Servo_Seq_Home, E_CM_Servo_Seq_Main, E_CM_Servo_Seq_NCWriteBoolParam, E_CM_Servo_Seq_Reset, E_CM_Servo_Seq_WritePositionBias, E_CM_Encoder_SeqWriteEncoderSettings, E_CM_Encoder_SeqWriteBias, E_CM_MotorDol_AF_Seq_MoveToPos, E_CM_MotorVFD_Lenze_i5x_DriveInit, E_CM_MotorVFD_Lenze_i5x_DriveReset, E_CM_MotorVFD_Lenze_i5x_ReadParam, E_CM_MotorVFD_Lenze_i5x_WriteParam, E_FB_Logger_Seq_Logic, E_LogToFile_Seq_DeleteFiles, E_SeqBase|
| `c_nSeqReady` |`INT`| `-1` | Sequence control value for READY state. Positive and negative numbers allowed, must be closer to zero then c_nSeqError. |E_MachineControlsManager_Seq_CtrlByStartStop, E_MachineControlsManager_Seq_CtrlByStartStopMode, E_CM_Servo_Seq_Base, E_CM_Servo_Seq_Home, E_CM_Servo_Seq_Main, E_CM_Servo_Seq_NCWriteBoolParam, E_CM_Servo_Seq_Reset, E_CM_Servo_Seq_WritePositionBias, E_CM_Encoder_SeqWriteEncoderSettings, E_CM_Encoder_SeqWriteBias, E_CM_MotorDol_AF_Seq_MoveToPos, E_CM_MotorVFD_Lenze_i5x_DriveInit, E_CM_MotorVFD_Lenze_i5x_DriveReset, E_CM_MotorVFD_Lenze_i5x_ReadParam, E_CM_MotorVFD_Lenze_i5x_WriteParam, E_FB_Logger_Seq_Logic, E_LogToFile_Seq_DeleteFiles, E_SeqBase|
| `c_nSeqError` |`INT`| `-2` | Sequence control value for ERROR state. Positive and negative numbers allowed, must be further from zero then c_nSeqReady. |E_MachineControlsManager_Seq_CtrlByStartStop, E_MachineControlsManager_Seq_CtrlByStartStopMode, E_CM_Servo_Seq_Base, E_CM_Servo_Seq_Home, E_CM_Servo_Seq_Main, E_CM_Servo_Seq_NCWriteBoolParam, E_CM_Servo_Seq_Reset, E_CM_Servo_Seq_WritePositionBias, E_CM_Encoder_SeqWriteEncoderSettings, E_CM_Encoder_SeqWriteBias, E_CM_MotorDol_AF_Seq_MoveToPos, E_CM_MotorVFD_Lenze_i5x_DriveInit, E_CM_MotorVFD_Lenze_i5x_DriveReset, E_CM_MotorVFD_Lenze_i5x_ReadParam, E_CM_MotorVFD_Lenze_i5x_WriteParam, E_FB_Logger_Seq_Logic, E_LogToFile_Seq_DeleteFiles, E_SeqBase|
| `c_nSeqNone` |`INT`| `-32768` | Sequence control value for a None state. Used in FB_SeqControl for optional step parameters |-|

