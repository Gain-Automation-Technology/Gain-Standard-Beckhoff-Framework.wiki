# GBL Library

**Version:** 2.1.13.4


---

## � Dependencies


### Library Dependencies

**Internal Gain Libraries:**
- **Gain Beckhoff Base Library** (`GBL_Base`)

**External Libraries:**
- **Tc2_EtherCAT** (`Tc2_EtherCAT`)
- **Tc2_IoFunctions** (`Tc2_IoFunctions`)
- **Tc2_Math** (`Tc2_Math`)
- **Tc2_MC2** (`Tc2_MC2`)
- **Tc2_MC2_Drive** (`Tc2_MC2_Drive`)
- **Tc2_Standard** (`Tc2_Standard`)
- **Tc2_System** (`Tc2_System`)
- **Tc2_TcpIp** (`Tc2_TcpIp`)
- **Tc2_Utilities** (`Tc2_Utilities`)
- **Tc2_XmlDataSrv** (`Tc2_XmlDataSrv`)
- **Tc3_EventLogger** (`Tc3_EventLogger`)
- **Tc3_Module** (`Tc3_Module`)


### Used By
The following libraries depend on this library:
- **GBL_HMI**
- **GBL_FlyingSaw**
- **GBL_Camming**
- **GBL_XTS**


---

## �📂 File Structure

```
GBL/
├── POUs/
│   ├── 📄 AMSNETID_TO_T_AmsNetID
│   ├── 📄 CM_Encoder
│   ├── 📄 CM_MotorDol
│   ├── 📄 CM_MotorDol_AF
│   ├── 📄 CM_MotorVFD_Lenze_i5xx
│   ├── 📄 CM_Servo_Base
│   ├── 📄 CM_Servo_Virtual
│   ├── 📄 CM_ServoAX5000
│   ├── 📄 CM_ServoAX8000
│   ├── 📄 CM_ServoEL72XX
│   ├── 📄 CM_ServoStepper
│   ├── 📄 CM_Valve
│   ├── 📄 F_afMulMatrix33_33
│   ├── 📄 F_bCalcDistanceAndTimeToChangeSpeed
│   ├── 📄 F_bInRange
│   ├── 📄 F_bInWindow
│   ├── 📄 F_bSeqControl_StaError
│   ├── 📄 F_bSeqControl_StaFinished
│   ├── 📄 F_CalcCubicEquation
│   ├── 📄 F_CalcLinearEquation
│   ├── 📄 F_CalcLinearFunctionFrom2Points
│   ├── 📄 F_CalcQuadraticEquation
│   ├── 📄 F_fCalcFloorModuloPosition
│   ├── 📄 F_fCalcShortestModuloStopPosition
│   ├── 📄 F_fCalcShortestStopPosition
│   ├── 📄 F_PackML_CntrlBitsToCntrlCmd
│   ├── 📄 F_PackML_GetNrOfSubStates
│   ├── 📄 F_ProgramError_Reset
│   ├── 📄 F_ProgramError_Set
│   ├── 📄 F_sCreateMessage
│   ├── 📄 F_SeqControl_Status
│   ├── 📄 F_sParseBuffer
│   ├── 📄 F_sParseMessage
│   ├── 📄 F_stMulMatrix13_33
│   ├── 📄 F_tCalcTravelTime
│   ├── 📄 F_tmTaskCycleTime
│   ├── 📄 FB_AlarmCollector
│   ├── 📄 FB_AlarmHandler
│   ├── 📄 FB_AlarmManager
│   ├── 📄 FB_AnalogInput
│   ├── 📄 FB_AnalogOutput
│   ├── 📄 FB_Base
│   ├── 📄 FB_CM_Base
│   ├── 📄 FB_CreateDirectory
│   ├── 📄 FB_DigitalInput
│   ├── 📄 FB_DigitalOutput
│   ├── 📄 FB_EM_Base
│   ├── 📄 FB_EtherCat_Diag
│   ├── 📄 FB_EtherCat_DisableSlaveAlarm
│   ├── 📄 FB_EtherCat_FrameDiag
│   ├── 📄 FB_EtherCat_Master
│   ├── 📄 FB_EtherCat_NetworkStatus
│   ├── 📄 FB_EthercatMasterInfo
│   ├── 📄 FB_FilterOnOffDelay
│   ├── 📄 FB_FilterRunningAverage
│   ├── 📄 FB_FilterShifting_MultiplePulse
│   ├── 📄 FB_FilterShifting_SinglePulse
│   ├── 📄 FB_FlashPulse
│   ├── 📄 FB_GBL_Logger
│   ├── 📄 FB_HMI_Base
│   ├── 📄 FB_Light
│   ├── 📄 FB_LoggerToDB
│   ├── 📄 FB_LoggerToFile
│   ├── 📄 FB_LoggerToOutput
│   ├── 📄 FB_MachineControlsManager
│   ├── 📄 FB_PackML
│   ├── 📄 FB_PackML_StatusManager
│   ├── 📄 FB_PidController
│   ├── 📄 FB_ProgramBase
│   ├── 📄 FB_ProgramError
│   ├── 📄 FB_PushButtonLight
│   ├── 📄 FB_ReadInstanceName
│   ├── 📄 FB_RunningTime
│   ├── 📄 FB_Scale
│   ├── 📄 FB_SeqControl
│   ├── 📄 FB_SeqLogger
│   ├── 📄 FB_SeqTimer
│   ├── 📄 FB_Simulation
│   ├── 📄 FB_StackLights
│   ├── 📄 FB_System
│   ├── 📄 FB_TcpIp
│   ├── 📄 FB_TcpIp_UsageExample
│   ├── 📄 FB_TOF_Retentive
│   ├── 📄 FB_TON_Retentive
│   ├── 📄 FB_UN_Base
│   ├── 📄 FB_XML
├── DUTs/
│   ├── 📄 E_Alarm_Actions
│   ├── 📄 E_Alarm_Severity
│   ├── 📄 E_CM_Encoder_SeqWriteBias
│   ├── 📄 E_CM_Encoder_SeqWriteEncoderSettings
│   ├── 📄 E_CM_Mode
│   ├── 📄 E_CM_MotorDol_AF_Seq_MoveToPos
│   ├── 📄 E_CM_MotorVFD_Lenze_i5x_DriveInit
│   ├── 📄 E_CM_MotorVFD_Lenze_i5x_DriveReset
│   ├── 📄 E_CM_MotorVFD_Lenze_i5x_ReadParam
│   ├── 📄 E_CM_MotorVFD_Lenze_i5x_WriteParam
│   ├── 📄 E_CM_MotorVFD_Lenze_i5xx_ErrorList
│   ├── 📄 E_CM_MotorVFD_Lenze_i5xx_MotorParamList
│   ├── 📄 E_CM_Servo_AxisType
│   ├── 📄 E_CM_Servo_CoupleState
│   ├── 📄 E_CM_Servo_ReferenceSwitchType
│   ├── 📄 E_CM_Servo_Seq_Base
│   ├── 📄 E_CM_Servo_Seq_CalculateBiasOffset
│   ├── 📄 E_CM_Servo_Seq_Home
│   ├── 📄 E_CM_Servo_Seq_Main
│   ├── 📄 E_CM_Servo_Seq_NCWriteBoolParam
│   ├── 📄 E_CM_Servo_Seq_Reset
│   ├── 📄 E_CM_Servo_Seq_WritePositionBias
│   ├── 📄 E_CreateDirectorySeq
│   ├── 📄 E_ECAT_CommState
│   ├── 📄 E_ECAT_SeqResetSlaves
│   ├── 📄 E_ECAT_StateChange
│   ├── 📄 E_FB_Logger_Seq_Logic
│   ├── 📄 E_LogSeverity
│   ├── 📄 E_MachineControlsManager_Seq_CtrlByStartStop
│   ├── 📄 E_MachineControlsManager_Seq_CtrlByStartStopMode
│   ├── 📄 E_MachineControlsManager_Type
│   ├── 📄 E_PackML_CntrlCmd
│   ├── 📄 E_PackML_Mode
│   ├── 📄 E_PackML_State
│   ├── 📄 E_SeqBase
│   ├── 📄 E_TCP_SeqSend
│   ├── 📄 E_XML_Seq
│   ├── 📄 ST_3DPoint
│   ├── 📄 ST_AlarmCollectedState
│   ├── 📄 ST_AlarmCollector_ActionStates
│   ├── 📄 ST_AlarmCollector_Config
│   ├── 📄 ST_AlarmHandler_Config
│   ├── 📄 ST_AlarmManager_Config
│   ├── 📄 ST_AlarmManager_ListEntry
│   ├── 📄 ST_Analog_Config
│   ├── 📄 ST_AnalogInput_Config
│   ├── 📄 ST_AnalogOutput_Config
│   ├── 📄 ST_CM_Base_Config
│   ├── 📄 ST_CM_MotorDol_AF_Config
│   ├── 📄 ST_CM_MotorDol_Config
│   ├── 📄 ST_CM_MotorDol_Statistics
│   ├── 📄 ST_CM_MotorVFD_Lenze_i5xx_CoE_ServiceDataObject
│   ├── 📄 ST_CM_MotorVFD_Lenze_i5xx_Comm_DriveToPlc
│   ├── 📄 ST_CM_MotorVFD_Lenze_i5xx_Comm_PlcToDrive
│   ├── 📄 ST_CM_MotorVFD_Lenze_i5xx_Config
│   ├── 📄 ST_CM_MotorVFD_Lenze_i5xx_Parameter
│   ├── 📄 ST_CM_MotorVFD_Lenze_i5xx_Statistics
│   ├── 📄 ST_CM_Servo_Config
│   ├── 📄 ST_CM_Valve_Config
│   ├── 📄 ST_CM_Valve_Config_Hw
│   ├── 📄 ST_CM_Valve_Statistics
│   ├── 📄 ST_ComplexValue
│   ├── 📄 ST_DigitalInput_Config
│   ├── 📄 ST_DigitalOutput_Config
│   ├── 📄 ST_ECAT_ExcludeSlaveAlarm
│   ├── 📄 ST_ECAT_Master_Config
│   ├── 📄 ST_ECAT_MasterDevState
│   ├── 📄 ST_ECAT_NetworkStatus_Config
│   ├── 📄 ST_ECAT_PortAddr
│   ├── 📄 ST_ECAT_SlaveState
│   ├── 📄 ST_ECAT_SlaveStateInfo
│   ├── 📄 ST_ECAT_SlaveStateInfoScanned
│   ├── 📄 ST_ECAT_TopologyData
│   ├── 📄 ST_Light_Config
│   ├── 📄 ST_MachineControlsManager_Config
│   ├── 📄 ST_PackML_Child
│   ├── 📄 ST_PackML_CntrlCmdBits
│   ├── 📄 ST_PackML_Command
│   ├── 📄 ST_PackML_Config
│   ├── 📄 ST_PackML_Status
│   ├── 📄 ST_ProgramError
│   ├── 📄 ST_PushButtonLight_Config
│   ├── 📄 ST_SeqControl_History
│   ├── 📄 ST_StackLightsWithHorn_Config
│   ├── 📄 ST_TCP_SendVariables
└── GVLs/
    ├── 📄 GVL_GBL
    ├── 📄 GVL_Logger
    ├── 📄 GVL_Network
    ├── 📄 GVL_TcpIpResponder
    ├── 📄 GVL_TwinCatChecks
    ├── 📄 Param_Alarms
    ├── 📄 Param_Machine
    ├── 📄 Param_PackML
    ├── 📄 Param_SequenceControl
    ├── 📄 Param_System
```

---

## 🔧 POUs (Program Organization Units)

### Function Blocks (FB)
- [CM_Encoder](CM_Encoder-(POU)-GBL)
- [CM_MotorDol](CM_MotorDol-(POU)-GBL)
- [CM_MotorDol_AF](CM_MotorDol_AF-(POU)-GBL)
- [CM_MotorVFD_Lenze_i5xx](CM_MotorVFD_Lenze_i5xx-(POU)-GBL)
- [CM_Servo_Base](CM_Servo_Base-(POU)-GBL)
- [CM_Servo_Virtual](CM_Servo_Virtual-(POU)-GBL)
- [CM_ServoAX5000](CM_ServoAX5000-(POU)-GBL)
- [CM_ServoAX8000](CM_ServoAX8000-(POU)-GBL)
- [CM_ServoEL72XX](CM_ServoEL72XX-(POU)-GBL)
- [CM_ServoStepper](CM_ServoStepper-(POU)-GBL)
- [CM_Valve](CM_Valve-(POU)-GBL)
- [FB_AlarmCollector](FB_AlarmCollector-(POU)-GBL)
- [FB_AlarmHandler](FB_AlarmHandler-(POU)-GBL)
- [FB_AlarmManager](FB_AlarmManager-(POU)-GBL)
- [FB_AnalogInput](FB_AnalogInput-(POU)-GBL)
- [FB_AnalogOutput](FB_AnalogOutput-(POU)-GBL)
- [FB_Base](FB_Base-(POU)-GBL)
- [FB_CM_Base](FB_CM_Base-(POU)-GBL)
- [FB_CreateDirectory](FB_CreateDirectory-(POU)-GBL)
- [FB_DigitalInput](FB_DigitalInput-(POU)-GBL)
- [FB_DigitalOutput](FB_DigitalOutput-(POU)-GBL)
- [FB_EM_Base](FB_EM_Base-(POU)-GBL)
- [FB_EtherCat_Diag](FB_EtherCat_Diag-(POU)-GBL)
- [FB_EtherCat_DisableSlaveAlarm](FB_EtherCat_DisableSlaveAlarm-(POU)-GBL)
- [FB_EtherCat_FrameDiag](FB_EtherCat_FrameDiag-(POU)-GBL)
- [FB_EtherCat_Master](FB_EtherCat_Master-(POU)-GBL)
- [FB_EtherCat_NetworkStatus](FB_EtherCat_NetworkStatus-(POU)-GBL)
- [FB_EthercatMasterInfo](FB_EthercatMasterInfo-(POU)-GBL)
- [FB_FilterOnOffDelay](FB_FilterOnOffDelay-(POU)-GBL)
- [FB_FilterRunningAverage](FB_FilterRunningAverage-(POU)-GBL)
- [FB_FilterShifting_MultiplePulse](FB_FilterShifting_MultiplePulse-(POU)-GBL)
- [FB_FilterShifting_SinglePulse](FB_FilterShifting_SinglePulse-(POU)-GBL)
- [FB_FlashPulse](FB_FlashPulse-(POU)-GBL)
- [FB_GBL_Logger](FB_GBL_Logger-(POU)-GBL)
- [FB_HMI_Base](FB_HMI_Base-(POU)-GBL)
- [FB_Light](FB_Light-(POU)-GBL)
- [FB_LoggerToDB](FB_LoggerToDB-(POU)-GBL)
- [FB_LoggerToFile](FB_LoggerToFile-(POU)-GBL)
- [FB_LoggerToOutput](FB_LoggerToOutput-(POU)-GBL)
- [FB_MachineControlsManager](FB_MachineControlsManager-(POU)-GBL)
- [FB_PackML](FB_PackML-(POU)-GBL)
- [FB_PackML_StatusManager](FB_PackML_StatusManager-(POU)-GBL)
- [FB_PidController](FB_PidController-(POU)-GBL)
- [FB_ProgramBase](FB_ProgramBase-(POU)-GBL)
- [FB_ProgramError](FB_ProgramError-(POU)-GBL)
- [FB_PushButtonLight](FB_PushButtonLight-(POU)-GBL)
- [FB_ReadInstanceName](FB_ReadInstanceName-(POU)-GBL)
- [FB_RunningTime](FB_RunningTime-(POU)-GBL)
- [FB_Scale](FB_Scale-(POU)-GBL)
- [FB_SeqControl](FB_SeqControl-(POU)-GBL)
- [FB_SeqLogger](FB_SeqLogger-(POU)-GBL)
- [FB_SeqTimer](FB_SeqTimer-(POU)-GBL)
- [FB_Simulation](FB_Simulation-(POU)-GBL)
- [FB_StackLights](FB_StackLights-(POU)-GBL)
- [FB_System](FB_System-(POU)-GBL)
- [FB_TcpIp](FB_TcpIp-(POU)-GBL)
- [FB_TcpIp_UsageExample](FB_TcpIp_UsageExample-(POU)-GBL)
- [FB_TOF_Retentive](FB_TOF_Retentive-(POU)-GBL)
- [FB_TON_Retentive](FB_TON_Retentive-(POU)-GBL)
- [FB_UN_Base](FB_UN_Base-(POU)-GBL)
- [FB_XML](FB_XML-(POU)-GBL)

### Functions (FUN)
- [AMSNETID_TO_T_AmsNetID](AMSNETID_TO_T_AmsNetID-(POU)-GBL)
- [F_afMulMatrix33_33](F_afMulMatrix33_33-(POU)-GBL)
- [F_bCalcDistanceAndTimeToChangeSpeed](F_bCalcDistanceAndTimeToChangeSpeed-(POU)-GBL)
- [F_bInRange](F_bInRange-(POU)-GBL)
- [F_bInWindow](F_bInWindow-(POU)-GBL)
- [F_bSeqControl_StaError](F_bSeqControl_StaError-(POU)-GBL)
- [F_bSeqControl_StaFinished](F_bSeqControl_StaFinished-(POU)-GBL)
- [F_CalcCubicEquation](F_CalcCubicEquation-(POU)-GBL)
- [F_CalcLinearEquation](F_CalcLinearEquation-(POU)-GBL)
- [F_CalcLinearFunctionFrom2Points](F_CalcLinearFunctionFrom2Points-(POU)-GBL)
- [F_CalcQuadraticEquation](F_CalcQuadraticEquation-(POU)-GBL)
- [F_fCalcFloorModuloPosition](F_fCalcFloorModuloPosition-(POU)-GBL)
- [F_fCalcShortestModuloStopPosition](F_fCalcShortestModuloStopPosition-(POU)-GBL)
- [F_fCalcShortestStopPosition](F_fCalcShortestStopPosition-(POU)-GBL)
- [F_PackML_CntrlBitsToCntrlCmd](F_PackML_CntrlBitsToCntrlCmd-(POU)-GBL)
- [F_PackML_GetNrOfSubStates](F_PackML_GetNrOfSubStates-(POU)-GBL)
- [F_ProgramError_Reset](F_ProgramError_Reset-(POU)-GBL)
- [F_ProgramError_Set](F_ProgramError_Set-(POU)-GBL)
- [F_sCreateMessage](F_sCreateMessage-(POU)-GBL)
- [F_SeqControl_Status](F_SeqControl_Status-(POU)-GBL)
- [F_sParseBuffer](F_sParseBuffer-(POU)-GBL)
- [F_sParseMessage](F_sParseMessage-(POU)-GBL)
- [F_stMulMatrix13_33](F_stMulMatrix13_33-(POU)-GBL)
- [F_tCalcTravelTime](F_tCalcTravelTime-(POU)-GBL)
- [F_tmTaskCycleTime](F_tmTaskCycleTime-(POU)-GBL)

### Programs (PRG)
_No Programs found._

### Other POUs
_No other POUs found._


---

## 📊 Data Types (DUTs)

### Enumerations (ENUM)
- [E_Alarm_Actions](E_Alarm_Actions-(DUT)-GBL)
- [E_Alarm_Severity](E_Alarm_Severity-(DUT)-GBL)
- [E_CM_Encoder_SeqWriteBias](E_CM_Encoder_SeqWriteBias-(DUT)-GBL)
- [E_CM_Encoder_SeqWriteEncoderSettings](E_CM_Encoder_SeqWriteEncoderSettings-(DUT)-GBL)
- [E_CM_Mode](E_CM_Mode-(DUT)-GBL)
- [E_CM_MotorDol_AF_Seq_MoveToPos](E_CM_MotorDol_AF_Seq_MoveToPos-(DUT)-GBL)
- [E_CM_MotorVFD_Lenze_i5x_DriveInit](E_CM_MotorVFD_Lenze_i5x_DriveInit-(DUT)-GBL)
- [E_CM_MotorVFD_Lenze_i5x_DriveReset](E_CM_MotorVFD_Lenze_i5x_DriveReset-(DUT)-GBL)
- [E_CM_MotorVFD_Lenze_i5x_ReadParam](E_CM_MotorVFD_Lenze_i5x_ReadParam-(DUT)-GBL)
- [E_CM_MotorVFD_Lenze_i5x_WriteParam](E_CM_MotorVFD_Lenze_i5x_WriteParam-(DUT)-GBL)
- [E_CM_MotorVFD_Lenze_i5xx_ErrorList](E_CM_MotorVFD_Lenze_i5xx_ErrorList-(DUT)-GBL)
- [E_CM_MotorVFD_Lenze_i5xx_MotorParamList](E_CM_MotorVFD_Lenze_i5xx_MotorParamList-(DUT)-GBL)
- [E_CM_Servo_AxisType](E_CM_Servo_AxisType-(DUT)-GBL)
- [E_CM_Servo_CoupleState](E_CM_Servo_CoupleState-(DUT)-GBL)
- [E_CM_Servo_ReferenceSwitchType](E_CM_Servo_ReferenceSwitchType-(DUT)-GBL)
- [E_CM_Servo_Seq_Base](E_CM_Servo_Seq_Base-(DUT)-GBL)
- [E_CM_Servo_Seq_CalculateBiasOffset](E_CM_Servo_Seq_CalculateBiasOffset-(DUT)-GBL)
- [E_CM_Servo_Seq_Home](E_CM_Servo_Seq_Home-(DUT)-GBL)
- [E_CM_Servo_Seq_Main](E_CM_Servo_Seq_Main-(DUT)-GBL)
- [E_CM_Servo_Seq_NCWriteBoolParam](E_CM_Servo_Seq_NCWriteBoolParam-(DUT)-GBL)
- [E_CM_Servo_Seq_Reset](E_CM_Servo_Seq_Reset-(DUT)-GBL)
- [E_CM_Servo_Seq_WritePositionBias](E_CM_Servo_Seq_WritePositionBias-(DUT)-GBL)
- [E_CreateDirectorySeq](E_CreateDirectorySeq-(DUT)-GBL)
- [E_ECAT_CommState](E_ECAT_CommState-(DUT)-GBL)
- [E_ECAT_SeqResetSlaves](E_ECAT_SeqResetSlaves-(DUT)-GBL)
- [E_ECAT_StateChange](E_ECAT_StateChange-(DUT)-GBL)
- [E_FB_Logger_Seq_Logic](E_FB_Logger_Seq_Logic-(DUT)-GBL)
- [E_LogSeverity](E_LogSeverity-(DUT)-GBL)
- [E_MachineControlsManager_Seq_CtrlByStartStop](E_MachineControlsManager_Seq_CtrlByStartStop-(DUT)-GBL)
- [E_MachineControlsManager_Seq_CtrlByStartStopMode](E_MachineControlsManager_Seq_CtrlByStartStopMode-(DUT)-GBL)
- [E_MachineControlsManager_Type](E_MachineControlsManager_Type-(DUT)-GBL)
- [E_PackML_CntrlCmd](E_PackML_CntrlCmd-(DUT)-GBL)
- [E_PackML_Mode](E_PackML_Mode-(DUT)-GBL)
- [E_PackML_State](E_PackML_State-(DUT)-GBL)
- [E_SeqBase](E_SeqBase-(DUT)-GBL)
- [E_TCP_SeqSend](E_TCP_SeqSend-(DUT)-GBL)
- [E_XML_Seq](E_XML_Seq-(DUT)-GBL)

### Structures (STRUCT)
- [ST_3DPoint](ST_3DPoint-(DUT)-GBL)
- [ST_AlarmCollectedState](ST_AlarmCollectedState-(DUT)-GBL)
- [ST_AlarmCollector_ActionStates](ST_AlarmCollector_ActionStates-(DUT)-GBL)
- [ST_AlarmCollector_Config](ST_AlarmCollector_Config-(DUT)-GBL)
- [ST_AlarmHandler_Config](ST_AlarmHandler_Config-(DUT)-GBL)
- [ST_AlarmManager_Config](ST_AlarmManager_Config-(DUT)-GBL)
- [ST_AlarmManager_ListEntry](ST_AlarmManager_ListEntry-(DUT)-GBL)
- [ST_Analog_Config](ST_Analog_Config-(DUT)-GBL)
- [ST_AnalogInput_Config](ST_AnalogInput_Config-(DUT)-GBL)
- [ST_AnalogOutput_Config](ST_AnalogOutput_Config-(DUT)-GBL)
- [ST_CM_Base_Config](ST_CM_Base_Config-(DUT)-GBL)
- [ST_CM_MotorDol_AF_Config](ST_CM_MotorDol_AF_Config-(DUT)-GBL)
- [ST_CM_MotorDol_Config](ST_CM_MotorDol_Config-(DUT)-GBL)
- [ST_CM_MotorDol_Statistics](ST_CM_MotorDol_Statistics-(DUT)-GBL)
- [ST_CM_MotorVFD_Lenze_i5xx_CoE_ServiceDataObject](ST_CM_MotorVFD_Lenze_i5xx_CoE_ServiceDataObject-(DUT)-GBL)
- [ST_CM_MotorVFD_Lenze_i5xx_Comm_DriveToPlc](ST_CM_MotorVFD_Lenze_i5xx_Comm_DriveToPlc-(DUT)-GBL)
- [ST_CM_MotorVFD_Lenze_i5xx_Comm_PlcToDrive](ST_CM_MotorVFD_Lenze_i5xx_Comm_PlcToDrive-(DUT)-GBL)
- [ST_CM_MotorVFD_Lenze_i5xx_Config](ST_CM_MotorVFD_Lenze_i5xx_Config-(DUT)-GBL)
- [ST_CM_MotorVFD_Lenze_i5xx_Parameter](ST_CM_MotorVFD_Lenze_i5xx_Parameter-(DUT)-GBL)
- [ST_CM_MotorVFD_Lenze_i5xx_Statistics](ST_CM_MotorVFD_Lenze_i5xx_Statistics-(DUT)-GBL)
- [ST_CM_Servo_Config](ST_CM_Servo_Config-(DUT)-GBL)
- [ST_CM_Valve_Config](ST_CM_Valve_Config-(DUT)-GBL)
- [ST_CM_Valve_Config_Hw](ST_CM_Valve_Config_Hw-(DUT)-GBL)
- [ST_CM_Valve_Statistics](ST_CM_Valve_Statistics-(DUT)-GBL)
- [ST_ComplexValue](ST_ComplexValue-(DUT)-GBL)
- [ST_DigitalInput_Config](ST_DigitalInput_Config-(DUT)-GBL)
- [ST_DigitalOutput_Config](ST_DigitalOutput_Config-(DUT)-GBL)
- [ST_ECAT_ExcludeSlaveAlarm](ST_ECAT_ExcludeSlaveAlarm-(DUT)-GBL)
- [ST_ECAT_Master_Config](ST_ECAT_Master_Config-(DUT)-GBL)
- [ST_ECAT_MasterDevState](ST_ECAT_MasterDevState-(DUT)-GBL)
- [ST_ECAT_NetworkStatus_Config](ST_ECAT_NetworkStatus_Config-(DUT)-GBL)
- [ST_ECAT_PortAddr](ST_ECAT_PortAddr-(DUT)-GBL)
- [ST_ECAT_SlaveState](ST_ECAT_SlaveState-(DUT)-GBL)
- [ST_ECAT_SlaveStateInfo](ST_ECAT_SlaveStateInfo-(DUT)-GBL)
- [ST_ECAT_SlaveStateInfoScanned](ST_ECAT_SlaveStateInfoScanned-(DUT)-GBL)
- [ST_ECAT_TopologyData](ST_ECAT_TopologyData-(DUT)-GBL)
- [ST_Light_Config](ST_Light_Config-(DUT)-GBL)
- [ST_MachineControlsManager_Config](ST_MachineControlsManager_Config-(DUT)-GBL)
- [ST_PackML_Child](ST_PackML_Child-(DUT)-GBL)
- [ST_PackML_CntrlCmdBits](ST_PackML_CntrlCmdBits-(DUT)-GBL)
- [ST_PackML_Command](ST_PackML_Command-(DUT)-GBL)
- [ST_PackML_Config](ST_PackML_Config-(DUT)-GBL)
- [ST_PackML_Status](ST_PackML_Status-(DUT)-GBL)
- [ST_ProgramError](ST_ProgramError-(DUT)-GBL)
- [ST_PushButtonLight_Config](ST_PushButtonLight_Config-(DUT)-GBL)
- [ST_SeqControl_History](ST_SeqControl_History-(DUT)-GBL)
- [ST_StackLightsWithHorn_Config](ST_StackLightsWithHorn_Config-(DUT)-GBL)
- [ST_TCP_SendVariables](ST_TCP_SendVariables-(DUT)-GBL)

### Unions (UNION)
_No Unions found._

### Other Data Types
_No other Data Types found._


---

## 🌐 Global Variable Lists (GVLs)

- [GVL_GBL](GVL_GBL-(GVL)-GBL)
- [GVL_Logger](GVL_Logger-(GVL)-GBL)
- [GVL_Network](GVL_Network-(GVL)-GBL)
- [GVL_TcpIpResponder](GVL_TcpIpResponder-(GVL)-GBL)
- [GVL_TwinCatChecks](GVL_TwinCatChecks-(GVL)-GBL)
- [Param_Alarms](Param_Alarms-(GVL)-GBL)
- [Param_Machine](Param_Machine-(GVL)-GBL)
- [Param_PackML](Param_PackML-(GVL)-GBL)
- [Param_SequenceControl](Param_SequenceControl-(GVL)-GBL)
- [Param_System](Param_System-(GVL)-GBL)


---

## ⚙️ Parameter Lists

- [Param_Alarms](Param_Alarms-(GVL)-GBL)
- [Param_Machine](Param_Machine-(GVL)-GBL)
- [Param_PackML](Param_PackML-(GVL)-GBL)
- [Param_SequenceControl](Param_SequenceControl-(GVL)-GBL)
- [Param_System](Param_System-(GVL)-GBL)


---


## 🔗 Quick Links

- [📄 All POUs Overview](POUs)
- [📄 All Data Types Overview](Data-Types)
- [🏠 Return to Home](Home)
- [📚 Library Documentation](PLC-Library-documentation)