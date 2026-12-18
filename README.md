# Battery and Supercapacitor Hybrid Storage

Project proposal for pairing battery energy storage with a supercapacitor to handle short bursts of demand.

**Full build guide:** wiring, parts list, firmware notes and bench photos are in the [complete Battery and Supercapacitor Hybrid Storage guide on SMB Robotics](https://smbrobotic.com/robotics-build-guides/battery-and-supercapacitor-hybrid-storage/).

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

## Pin assignments

Pin allocation is pending in the available project records.

## Setup and verification

1. Read the proposal as a power-sharing concept and compare the roles assigned to the battery and supercapacitor.
2. Document low-voltage model results and component selection as separate design milestones.

## Configuration notes

- The authored slide deck is a proposal. An implemented circuit and pinout are open.

## Components

| Component | Use | Verified model or detail |
| --- | --- | --- |
| Battery branch | Supplies sustained demand in the proposal | Proposed component class |
| Supercapacitor branch | Supports transient demand in the proposal | Proposed component class |
| Bidirectional DC–DC interface | Connects the storage branch to the bus | Proposed subsystem |
| Power-sharing controller | Allocates demand between storage branches | Proposed subsystem |

## Release notes

- The supplied design artifact is a system proposal. The component list identifies proposed subsystems and implementation files remain open.

## Built by SMB Robotics

This project was built and tested by [SMB Robotics](https://smbrobotic.com/), an engineering team in Pakistan. Browse more open builds in our [ESP32 project ideas we have actually built](https://smbrobotic.com/esp32-project-ideas/). Need a custom version? See our [custom robotics services](https://smbrobotic.com/custom-robotics-services/) and [custom PCB design services](https://smbrobotic.com/custom-pcb-design-services/).
