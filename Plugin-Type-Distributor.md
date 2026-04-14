# Type Distributor Plugin

## Overview

The **Type Distributor** plugin imports bay templates from an SSD (System Specification Description) file and applies them to bays in an SCD (Substation Configuration Description) file. It then lets users assign the resulting logical nodes to `S-IED` (IED) access points via drag-and-drop.

The end-to-end workflow has five main steps:

1. Import an SSD file and parse its bay types, equipment templates, and data type templates.
2. Select an SCD bay and a matching bay type from the imported SSD.
3. Validate the match; manually resolve ambiguous equipment when needed.
4. Apply the bay type, which inserts all required SCL edits in one undoable transaction.
5. Drag `Function` and `EqFunction` content from the SSD panel onto `S-IED` access points to assign logical nodes.

### High-level architecture

The plugin is organized as a three-layer pipeline:

| Layer | Location | Responsibility |
|---|---|---|
| UI | `src/ui/components/` | Collect user intent: import, select, validate, apply, drag-and-drop |
| Headless state & logic | `src/headless/` | Reactive stores; parsing; equipment matching and validation rules |
| SCL edit layer | `src/headless/scl/` | Turn validated intent into concrete `Insert`, `SetAttributes`, and `Remove` edits |

```
plugin.svelte
  └── ui/components/
        ├── toolbar.svelte          (SSD import, bay-level controls)
        └── views/type-distributor-view.svelte
              ├── columns/bay-type/ (bay type selection, validation, details)
              └── columns/s-ied/    (S-IED search, create IED/AP, drag-and-drop targets)

headless/
  ├── stores/      reactive state (ssdImportStore, bayStore, equipmentMatchingStore, …)
  ├── actions/     use-case entry points (applyBayType, validateBayType, createIed, …)
  ├── domain/      pure matching and type-resolution business rules
  ├── ssd-parsing/ parses SSD into in-memory model
  └── scl/         XML query helpers and edit builders
```

---

## Prerequisites

- **OpenSCD** running with a valid SCD file loaded.
- An **SSD file** that contains:
  - `BayType` elements with `ConductingEquipment`, `EqFunction`, and `Function` definitions.
  - `DataTypeTemplates` (`LNodeType`, `DOType`, `DAType`, `EnumType`) referenced by those bay types.
- The SCD bays to be updated must already contain the relevant `ConductingEquipment` elements.

---

## Installation

### From the built artifact

The plugin is published to the `dist/` directory. Register it in OpenSCD by pasting the served URL into the OpenSCD plugin manager:

| Mode | URL |
|---|---|
| Standalone dev server | `http://localhost:4127/src/plugin.js` |
| Integrated (watch + preview) | `http://localhost:41127/index.js` |

### Building locally

From the repository root, install and build all shared dependencies first:

```bash
pnpm dependencies:install+build
```

Then start the plugin:

```bash
cd packages/plugins/type-distributor
pnpm install

pnpm dev          # standalone dev server (mock SCD)
pnpm integrated   # build:watch + preview for use against a live OpenSCD instance
```

### Plugin props (OpenSCD contract)

The plugin registers itself as a custom element with these reflected props, wired automatically by OpenSCD:

| Prop | Type | Description |
|---|---|---|
| `doc` | Object | The live SCD XML document |
| `docName` | String | Name of the loaded SCD file |
| `editCount` | Number | Increments on every document change |
| `locale` | String | UI locale |
| `pluginType` | String | Plugin category as set in OpenSCD |
| `isCustomInstance` | Boolean | Whether the plugin is running as a custom instance |

---

## Usage

### 1. Import an SSD file

Open the Type Distributor plugin and use the toolbar to import an SSD file (file picker or drag-and-drop). The plugin parses and stores:
- All `BayType` definitions (names, UUIDs, contained equipment and function templates).
- All `DataTypeTemplates` required by those bay types.

### 2. Select a target bay

Navigate to the bay in the SCD that you want to update. The plugin displays the selected bay name and confirms whether it already has a bay-type assignment.

### 3. Select a bay type

View the list of available bay types from the imported SSD. Select the one whose structure matches your SCD bay.

The plugin validates the selection automatically, checking:
- Whether changing the bay type would conflict with existing `LNode` connections.
- Whether the SCD bay and the bay type contain the same number of `ConductingEquipment` per `type`.
- Whether the match is ambiguous (multiple templates of the same equipment type) and therefore requires manual resolution.

### 4. Handle manual matching (when required)

If validation finds ambiguous equipment (e.g., two `CBR` templates for two `CBR` instances), the plugin prompts you to pick a template for each ambiguous item:

1. A list of equipment requiring manual intervention is displayed.
2. For each row, choose the correct template from the dropdown. The list is filtered to compatible types and remaining available instances.
3. The **Apply** button remains disabled until all ambiguous items are resolved.

**Example:**

```
SCD equipment:  CB1 (CBR), CB2 (CBR)
Bay type:       CircuitBreaker_A (CBR), CircuitBreaker_B (CBR)

→ Assign CB1 → CircuitBreaker_A
→ Assign CB2 → CircuitBreaker_B
```

### 5. Apply the bay type

Click **Apply**. The plugin commits a single undoable OpenSCD transaction that:

- Updates the bay with the selected bay-type identity (`templateUuid`, name).
- Updates `ConductingEquipment` attributes and persists `templateUuid` mappings.
- Inserts `EqFunction` elements (per equipment) and `Function` elements (bay-level).
- Inserts all required `DataTypeTemplates` entries in dependency order.

### 6. Assign LNodes to an S-IED

Drag a `Function` or `EqFunction` card from the SSD panel onto an IED access point in the S-IED column:

- The plugin creates an `LDevice` in the target access point with a deterministic `inst` name:
  - Equipment function: `EquipmentName_FunctionName_XXXXXXXX`
  - Bay function: `FunctionName_XXXXXXXX`
  - LD0: `LD0_AccessPointName`
  
  `XXXXXXXX` is the first 8 characters of the source template's `uuid` attribute (hyphens stripped).

- `LNode` elements in the bay receive `iedName` and `ldInst` attributes pointing to the new `LDevice`.
- Assigned cards are greyed out to prevent duplicate assignment.

### 7. Manage S-IEDs

The S-IED column also provides:
- **Search** for existing IEDs.
- **Create IED & Access Point** dialog (multi-step Zod-validated form) to add a new IED + one or more access points, or to add access points to an existing IED.
- **Delete** actions for IED, access point, `LDevice`, and `LNode`.
- **Rename** actions for IED and access point.

---

## Key concepts

### SSD vs SCD

| Term | Role |
|---|---|
| **SSD** | Template source — contains `BayType` definitions used as a blueprint |
| **SCD** | Target document — contains the concrete bays and IEDs being configured |

### Bay types

A **bay type** is an abstract description of a bay in the SSD. It contains:
- `ConductingEquipment` templates (with type, name, and UUID).
- `EqFunction` children on equipment templates (logical node groups per equipment).
- Bay-level `Function` elements (logical node groups for the bay as a whole).

### Equipment matching

Connecting an SCD bay to a bay type requires mapping each SCD `ConductingEquipment` instance to the correct template. The plugin uses two explicit modes:

**`matchEquipmentForInitialApply`** (three passes):
1. Reuse persisted `templateUuid` mappings that already exist on the element.
2. Apply manual matches chosen by the user.
3. Fall back to type-based matching for anything still unmatched.

**`matchEquipmentForPersistedBay`** (strict):
- Accepts only stored `templateUuid` mappings.
- Does not use manual matches or type fallback.
- Preserves equipment identity on repeated visits to the same bay.

### Assigned LNodes tracking

An `AssignedLNodesStore` maintains an index of all LNodes already assigned to an IED. Each LNode is keyed by:

```
parentUuid:functionScopeUuid:lnClass:lnType:lnInst
```

This prevents duplicate assignment and keeps drag-and-drop targets visually accurate. The store rebuilds automatically on mount, bay selection change, and any document edit.

When a `ConductingEquipment` has multiple `EqFunction` children with the same `name`, the store uses **position-based matching** to correctly identify which template instance each SCD element corresponds to.

### Insert arrays and edit accumulation

All XML changes are expressed as arrays of `Insert`, `SetAttributes`, or `Remove` objects (from `@openscd/oscd-api`) and committed in a single `editor.commit(...)` call. This makes every multi-step action fully undoable as one transaction.

Builder naming convention:

| Prefix | Return type |
|---|---|
| `buildInserts*` | `Insert[]` |
| `buildUpdates*` | `SetAttributes[]` |
| `buildRemoves*` | `Remove[]` |
| `buildEdits*` | mixed union |

### IED vs S-IED terminology (ADR 0003)

- **`IED`** is used in code, XML queries, tests, and the data model (matches the SCL element name).
- **`S-IED`** is used in UI labels and user-facing documentation to help users distinguish the assignment target from other IED references.

---

## Troubleshooting

| Symptom | Cause | Solution |
|---|---|---|
| "Manual matching required" shown | Multiple templates share the same equipment type | Use the manual matching UI to assign a specific template to each ambiguous equipment item |
| "Type mismatch between SCD and BayType" | Equipment count per type differs between SCD bay and bay type | Adjust the SCD bay structure or choose a different bay type |
| Apply button stays disabled | Not all ambiguous equipment has been matched, or a type-count mismatch exists | Resolve all validation errors in the equipment matching panel |
| Missing data types after apply | Dependency resolution failure | Check the browser console for errors and report the issue |
| Second same-named `EqFunction` never gets `iedName` set | Older bug: name-only lookup always resolved to the first match | Update to the latest version; the fix uses position-based matching |
| Reassigning an already-applied bay shuffles equipment unexpectedly | Type-based fallback rematch | Persisted `templateUuid` values are used first — ensure you are on the latest version which enforces persisted mappings on revisit |

### Known limitations

- The **SLD (Single Line Diagram) column** in the three-column view is currently a placeholder and not yet implemented.
- The plugin does not validate that the SSD file itself is conformant to IEC 61850 schema rules before parsing.
- `matchEquipmentForPersistedBay` requires all `templateUuid` mappings to be present; a bay with partial mappings from a previous version may not load correctly.

---

## Related documentation

- [Source overview](../packages/plugins/type-distributor/docs/structure/source-overview.md) — folder layout and module boundaries
- [Workflow and data flow](../packages/plugins/type-distributor/docs/structure/workflow-and-data-flow.md) — end-to-end data flow diagrams
- [Equipment matching concept](../packages/plugins/type-distributor/docs/concepts/equipment-matching.md)
- [Assigned LNodes tracking](../packages/plugins/type-distributor/docs/concepts/assigned-lnodes-tracking.md)
- [Insert arrays and edit accumulation](../packages/plugins/type-distributor/docs/concepts/insert-arrays.md)
- [Create IED & AP dialog](../packages/plugins/type-distributor/docs/concepts/create-ied-ap-dialog-form.md)
- [Contributing guide](../packages/plugins/type-distributor/docs/contributing.md)
- [ADR index](../packages/plugins/type-distributor/docs/adr/README.md)
