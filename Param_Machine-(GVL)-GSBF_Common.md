
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [GVLs](GVLs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/PARAMs/Param_Machine.TcGVL](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/PARAMs/Param_Machine.TcGVL)

# Param_Machine (GVL)

## 🏗️ Parameter Structure

```mermaid
classDiagram
    class Param_Machine {
        <<GVL Parameters>>
        INT c_nMachineControlsManager_NrOfStartButtons = 1
        INT c_nMachineControlsManager_NrOfStopButtons = 1
        INT c_nNrOfEthercatMasters = 4
        INT c_nMaxNrOfUnits = 25
        INT c_nCmValve_MaxNrOfFeedbacks = 10
        INT c_nCmMotorVfdLenzeI5xx_NrOfDriveParams = 5
        INT c_nCmMotorVfdLenzeI5xx_NrOfMotorParams = 9
        BOOL c_bIOLoggerEnable = FALSE
    }

    %% Styling
    classDef paramClass fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    class Param_Machine:::paramClass
```

## 🌐 Variables


| Name | Type | Init | Description | Used By |
| ---- | ---- | ---- | ----------- | ------- |
| `c_nMachineControlsManager_NrOfStartButtons` |`INT`| `1` | Number of start buttons available at the Machine Controls Manager |FB_MachineControlsManager, FB_MachineControlsManager_Config|
| `c_nMachineControlsManager_NrOfStopButtons` |`INT`| `1` | Number of stop buttons available at the Machine Controls Manager |FB_MachineControlsManager, FB_MachineControlsManager_Config|
| `c_nNrOfEthercatMasters` |`INT`| `4` | Actual number of EthercatMasters available |FB_System, FB_EtherCat_NetworkStatus|
| `c_nMaxNrOfUnits` |`INT`| `25` | Maximum number of Units |FB_MachineControlsManager|
| `c_nCmValve_MaxNrOfFeedbacks` |`INT`| `10` | CM_Valve max number of feedbacks (On and Off together is 1 feedback) |-|
| `c_nCmMotorVfdLenzeI5xx_NrOfDriveParams` |`INT`| `5` | CM_MotorVFD_Lenze_i5xx number of drive parameters |-|
| `c_nCmMotorVfdLenzeI5xx_NrOfMotorParams` |`INT`| `9` | CM_MotorVFD_Lenze_i5xx number of motor parameters |-|
| `c_bIOLoggerEnable` |`BOOL`| `FALSE` | Write data of digital and analoge IO to the logger |FB_AnalogInput, FB_AnalogOutput, FB_DigitalInput, FB_DigitalOutput|

