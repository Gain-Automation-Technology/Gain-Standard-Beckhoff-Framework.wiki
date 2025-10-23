
<div style="margin-bottom: 12px;">
	<a href="../" style="text-decoration:none;">⬅️ Back to GBL Library</a>
</div>

[Home](Home) · [GVLs](GVLs) · [GBL](GBL-library)

Source: [GBL/PARAMs/Param_SequenceControl.TcGVL](https://github.com/Gain-Automation-Technology/GBL/blob/main/GBL/PARAMs/Param_SequenceControl.TcGVL)

# Param_SequenceControl (GVL)

## Parameter Structure

```mermaid
classDiagram
    class Param_SequenceControl {
        &amp;lt;&amp;lt;GVL Parameters&amp;gt;&amp;gt;
        INT c_nSeqIdle = 0
        INT c_nSeqStart = 1
        INT c_nSeqReady = -1
        INT c_nSeqError = -2
    }

    %% Styling
    classDef paramClass fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    class Param_SequenceControl paramClass
```

## Variables

| Name | Type | Init | Description | Used By |
| ---- | ---- | ---- | ----------- | ------- |
| `c_nSeqIdle` |`INT`| `0` | Sequence control value for IDLE state. Zero is highly recommended value. ||
| `c_nSeqStart` |`INT`| `1` | Sequence control value for START state. Only positive numbers allowed. ||
| `c_nSeqReady` |`INT`| `-1` | Sequence control value for READY state. Positive and negative numbers allowed, must be closer to zero then c_nSeqError. ||
| `c_nSeqError` |`INT`| `-2` | Sequence control value for ERROR state. Positive and negative numbers allowed, must be further from zero then c_nSeqReady. ||


