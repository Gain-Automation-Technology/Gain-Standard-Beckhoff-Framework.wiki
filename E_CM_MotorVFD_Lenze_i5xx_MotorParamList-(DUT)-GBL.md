
<div style="margin-bottom: 12px;">
	<a href="GBL-library" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [Data Types](Data-Types) · [GBL](GBL-library)

Source: [GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/E_CM_MotorVFD_Lenze_i5xx_MotorParamList.TcDUT](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/POUs/4_Control_Modules/Motor/CM_MotorVFD/CM_MotorVFD_Lenze_i5xx/_DUTs/E_CM_MotorVFD_Lenze_i5xx_MotorParamList.TcDUT)

# E_CM_MotorVFD_Lenze_i5xx_MotorParamList (ENUM)

## Structure

```mermaid
classDiagram
    class E_CM_MotorVFD_Lenze_i5xx_MotorParamList {
        &lt;&lt;enumeration&gt;&gt;
        RatedPower = 0
        RatedMotorSpeed = 1
        RatedCurrent = 2
        RatedVoltage = 3
        RatedFrequency = 4
        CosinePhi = 5
        MaxMotorSpeed = 6
        AccelerationTime = 7
        DeccelerationTime = 8
    }

    %% Styling
    classDef enumClass fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    class E_CM_MotorVFD_Lenze_i5xx_MotorParamList enumClass
```

## Members

| Name | Type | Init | Description |
| ---- | ---- | ---- | ----------- |
| `RatedPower` |``| `0` |  |
| `RatedMotorSpeed` |``| `1` |  |
| `RatedCurrent` |``| `2` |  |
| `RatedVoltage` |``| `3` |  |
| `RatedFrequency` |``| `4` |  |
| `CosinePhi` |``| `5` |  |
| `MaxMotorSpeed` |``| `6` |  |
| `AccelerationTime` |``| `7` |  |
| `DeccelerationTime` |``| `8` |  |

## Declaration

```st
(* Enumeration with the list of default motor parameters of Lenze i5xx VFD *)
{attribute &#39;qualified_only&#39;}
{attribute &#39;strict&#39;}
{attribute &#39;to_string&#39;}
TYPE E_CM_MotorVFD_Lenze_i5xx_MotorParamList :
(
	RatedPower			:= 0,
    RatedMotorSpeed		:= 1,
    RatedCurrent		:= 2,
    RatedVoltage		:= 3,
    RatedFrequency		:= 4,
    CosinePhi			:= 5,
    MaxMotorSpeed		:= 6,
    AccelerationTime	:= 7,
    DeccelerationTime	:= 8
)INT;
END_TYPE
```

