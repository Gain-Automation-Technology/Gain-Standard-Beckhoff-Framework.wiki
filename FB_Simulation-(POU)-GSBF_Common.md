
<div style="margin-bottom: 12px;">
	<a href="GSBF_Common-library" style="text-decoration:none;">⬅️ Back to GSBF_Common Library</a>
</div>

[Home](Home) · [POUs](all-POUs) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/POUs/5_Auxiliary/Simulation/FB_Simulation.TcPOU](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/main/GSBF_Common/POUs/5_Auxiliary/Simulation/FB_Simulation.TcPOU)


# FB_Simulation (FUNCTION_BLOCK)

## Contents

- [Class Diagram](#class-diagram)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [InOuts](#inouts)
- [Properties](#properties)
- [Methods](#methods)

This function gives easy to use statusses about simulation, such as simulation on, off, osr and osf

## Class Diagram
```mermaid
classDiagram
    class FB_Simulation {
        +i_bReqSimulationOn : BOOL
        +q_bStaOn : BOOL
        +q_bStaOff : BOOL
        +q_bStaOsr : BOOL
        +q_bStaOsf : BOOL
    }

    class fb_base {
    }

    FB_Simulation --|> fb_base : extends
```







