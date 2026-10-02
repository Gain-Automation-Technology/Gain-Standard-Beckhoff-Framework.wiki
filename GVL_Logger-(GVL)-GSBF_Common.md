[Home](Home) · [GSBF_Common](GSBF_Common-library)

Source: [GSBF_Common/GVLs/GVL_Logger.TcGVL](https://github.com/Gain-Automation-Technology/GSBF_Common/blob/v1.5.0.0/GSBF_Common/GVLs/GVL_Logger.TcGVL)


# GVL_Logger (GVL)

## Class Diagram

```mermaid
classDiagram
    class GVL_Logger {
        <<GVL Parameters>>
        FB_LoggerCore g_fbLogger
        FB_LoggerCore g_fbIOLogger
        BOOL g_osrWriteAnalogToLogger
    }

    %% Styling
    classDef paramClass fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    class GVL_Logger:::paramClass
```

## Variables

| Name | Type | Init | Description | Used By |
| ---- | ---- | ---- | ----------- | ------- |
| `g_fbLogger` |[FB_LoggerCore](FB_LoggerCore-%28POU%29-GSBF_Common)| `` | Common logger |-|
| `g_fbIOLogger` |[FB_LoggerCore](FB_LoggerCore-%28POU%29-GSBF_Common)| `` | Logger for the IO |-|
| `g_osrWriteAnalogToLogger` |`BOOL`| `` | Global puls to write analog values to logger |-|

