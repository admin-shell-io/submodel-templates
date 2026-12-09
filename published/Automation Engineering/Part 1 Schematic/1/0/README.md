# Automation Engineering Part 1: Schematic (Version 1.0)

This is a Submodel template specification for the Asset Administration Shell.

## Scope of the Submodel

Engineering a system produces structured information: which devices are installed, how they are electrically and mechanically connected, what technical properties they have, and how they should be maintained throughout the system's lifecycle. This information is created by engineers using specialized tools — ECAD software for electrical schematics, CAD tools for mechanical design, PLC environments for control logic. Each tool stores its data in a proprietary format.

As a result, sharing engineering information between tools, between engineering disciplines, or between the manufacturer and the operator typically requires manual effort or expensive custom interfaces. This fragmentation forces manual re-entry or custom interfaces whenever engineering data crosses a tool, discipline, or organisational boundary.

This document is Part 1 of the AutomationEngineering submodel family (IDTA 02037), which covers automation engineering across disciplines and lifecycle phases. The overall use case context and cross-cutting design decisions are described in the [AutomationEngineering Guideline (IDTA 02037-0)](../../../Guideline%20Automation%20Engineering/IDTA%2002037-0-0_Guideline_AutomationEngineering.pdf).

A schematic records the logical topology of a system across engineering disciplines. The electrical schematic is one such document. It represents the topology of a system at the logical level: which devices are present, and how are they connected to each other — independent of the physical routing, drawing layout, or page organization.

This submodel covers device topology and connection information: which devices are present, how they are connected, and which parts and components fulfil each device role. The model is discipline-agnostic.

The following are examples of information that is explicitly out of scope — the list is not exhaustive:
Technical specifications, hierarchical structures, and part data are covered by referenced submodels (IDTA 02003, IDTA 02011, IDTA 02011-1).
Spatial positioning of hardware, runtime control logic, simulation models, process engineering data, and CAD geometry are not covered.
Vendor-internal tool data — authoring-tool-specific project organization, drawing layout, symbol placement — is not included; authoring tools manage this data internally.
Asset-level identity data (manufacturer name, serial number, product designation) is in Digital Nameplate (IDTA 02006).

## About this version

This version is the first version officially published by IDTA.

## Difference to prior versions

No prior versions were officially published.
