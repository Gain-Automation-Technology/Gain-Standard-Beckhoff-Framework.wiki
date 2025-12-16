
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/3_Equipment_Modules/Base/FB_EM_Base.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/3_Equipment_Modules/Base/FB_EM_Base.TcPOU)


# FB_EM_Base (FUNCTION_BLOCK)




## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Properties](#properties)
- [Methods](#methods)


## Class Diagram
```mermaid
classDiagram
    class FB_EM_Base {
        +i_bReqEnable : BOOL
        +i_bReqReset : BOOL
        +i_bStaSafetyOk : BOOL
        +i_bReqSimulationOn : BOOL
        +i_itfPackML_Parent : ITF_PackML_Parent
        +i_itfAlarmCollector_Parent : ITF_AlarmCollector
        +q_bStaEnabled : BOOL
        +q_stStaPackML : ST_PackML_Status
        +p_bStaEnable : BOOL
        +p_bStaSimulation_On : BOOL
        +p_itfAlarmCollector : ITF_AlarmCollector
        +p_rstStaPackML : REFERENCE TO ST_PackML_Status
        +p_sInstancePath : T_MaxString [FB_Base]
        +m_AddHmi()
        +m_Main()
    }

    class FB_BaseExt {
    }

    FB_EM_Base --|> FB_BaseExt : extends

    class ITF_EM_Base {
        <<interface>>
    }

    FB_EM_Base ..|> ITF_EM_Base : implements
```

## 📥 Inputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `i_bReqEnable` | `BOOL` |  | Request to enable the module |
| `i_bReqReset` | `BOOL` |  | Request reset of all alarms etc.. |
| `i_bStaSafetyOk` | `BOOL` |  | Emergencystops are Ok |
| `i_bReqSimulationOn` | `BOOL` |  | Request simulation, no hardware used/needed |
| `i_itfPackML_Parent` | `ITF_PackML_Parent` |  | Interface to the parent Omac PackML |
| `i_itfAlarmCollector_Parent` | `ITF_AlarmCollector` |  | Interface of the parent alarm collector |




## 📤 Outputs
| Name | Type | Inherited From | Description |
| ---- | ---- | -------------- | ----------- |
| `q_bStaEnabled` | `BOOL` |  |  |
| `q_stStaPackML` | `ST_PackML_Status` |  | PackML |





## 📋 Properties
| Name | Type | Inherited From | Description |
| ---- | ---- | ---------- | ----------- |
| `p_bStaEnable` | `BOOL` |  | Get 'Enabled'  status |
| `p_bStaSimulation_On` | `BOOL` |  |  |
| `p_itfAlarmCollector` | `ITF_AlarmCollector` |  | Property to get Alarm Collector status |
| `p_rstStaPackML` | `REFERENCE TO ST_PackML_Status` |  |  |
| `p_sInstancePath` | `T_MaxString` | FB_Base |  |

## 🔧 Methods
<details>
<summary><strong>m_AddHmi</strong></summary>

Method to add HMI.
Returns TRUE if HMI is added.
#### Parameters

| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| `i_itfHmi` | `ITF_Hmi_Base` | INPUT | Hmi interface |
</details>
<details>
<summary><strong>m_Main</strong></summary>

Main method of the FB
</details>
