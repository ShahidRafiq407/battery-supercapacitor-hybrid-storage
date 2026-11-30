# Battery and Supercapacitor Hybrid Storage

Project proposal for pairing battery energy storage with a supercapacitor to handle short bursts of demand.

**Stage** · Design proposal

## Proposed workflow

```mermaid
flowchart TD
    n0["Load demand"] --> n1["Proposed power-sharing control"]
    n1["Proposed power-sharing control"] --> n2["Battery and supercapacitor paths"]
    n2["Battery and supercapacitor paths"] --> n3["Proposed DC bus"]
```

## Project notes

- The design proposal outlines a bidirectional DC–DC interface and a power-sharing controller.
- The proposed strategy assigns transient loads to the supercapacitor while the battery handles sustained demand.
