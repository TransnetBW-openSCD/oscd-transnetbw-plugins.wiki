# Type Distributor Plugin

## When do I need "Type Distributor" and what can I do?

The Type Distributor plugin lets you apply standardised bay templates from an SSD file to the bays in your SCD project. Once a bay type is applied, you can assign the resulting functions to specification IEDs (S-IEDs) so that every logical node ends up correctly linked to the right device.

A typical use case: your project defines a "Reactor Bay" template with a specific set of equipment and functions. Instead of configuring each bay individually, you import the template once and apply it to as many bays as needed — the plugin handles all the assignments in the background.

---

## Overview — Main Interface

When you open the Type Distributor you will see a three-column layout:

<div align="center"><img src="type-distributor/overview.png" width="900" alt="Type Distributor main interface with SLD, S-IEDs, and Bay Type columns"></div>

| Column | Purpose |
|---|---|
| **SLD** | Single Line Diagram — reserved for a future graphical view of the substation |
| **S-IEDs** | Lists the specification intelligent electronic devices in your project and their access points |
| **Bay Type** | Shows the available bay types from the imported SSD file and the equipment functions within a selected bay type |

In the top-right corner you will find the **Select a bay** dropdown and the **Import SSD File** button — these are the two controls you need to start working.

---

## Step 1 — Import an SSD File

Click the **Import SSD File** button in the top-right corner and select your SSD file. The plugin reads all available bay templates from it and makes them available in the **Bay Type** column on the right.

<div align="center"><img src="type-distributor/import.png" width="500" alt="Select a bay dropdown and Import SSD File button in the toolbar"></div>

* Bay templates are previously created with the Type Designer plugin.

---

## Step 2 — Select a Bay

Use the **Select a bay** dropdown to choose which bay in your SCD project you want to work with. The list shows all bays currently in the open SCD file.

<div align="center"><img src="type-distributor/select-bay.png" width="420" alt="Select Bay dropdown"></div>

---

## Step 3 — Select a Bay Type

After selecting a bay, open the **Select Bay Type** dropdown in the right column. It lists all the bay types found in the imported SSD file. Pick the one that matches the structure of your selected bay.

<div align="center"><img src="type-distributor/2-select-bay-type.png" width="420" alt="Select Bay Type dropdown with Reactor_Bay option highlighted"></div>

The plugin automatically checks that the bay type is compatible with your bay.

---

## Step 4 — Equipment Matching (if required)

Sometimes a bay type contains multiple pieces of equipment of the same kind — for example, several disconnectors. In that case the plugin cannot automatically decide which template belongs to which physical equipment, and it will ask you to make the assignment manually.

<div align="center"><img src="type-distributor/if-needed-do-equipment-matching.png" width="560" alt="Equipment Matching panel with dropdowns to assign templates to ambiguous equipment"></div>

A panel lists every item that needs a decision. Use the **Select template** dropdown next to each equipment name to pick the correct template. Once every item has been assigned, the **Apply** button becomes active and you can proceed.

> **Tip:** After applying a bay type you can reopen the matching panel by clicking **Edit Matching** in the Bay Type column. This is currently only possible before the first Lnode assignment.

---

## Step 5 — Set Up S-IEDs

Before you can assign any functions you need at least one IED with an access point in the **S-IEDs** column.

### Creating a New IED and Access Point

Click the **Add** button at the bottom of the S-IEDs column to open the creation dialog. Fill in the IED name (required) and an optional description.

<div align="center"><img src="type-distributor/create-s-ied-and-ap.png" width="420" alt="Create New IED form with name and description fields, and Add Access Point section below"></div>

Below the IED fields you can immediately add a first access point by entering its name. Use **Create Multiple Access Points** to add several access points at once, or click **Create IED & Access Point** to finish.

### Adding More Access Points to an Existing IED

If you need to add another access point to an IED that already exists, open the same dialog by clicking **Add**. Select the existing IED from the **Search S-IEDs** dropdown at the top — the form switches to "add access point" mode for that IED.

<div align="center"><img src="type-distributor/create-muliplte-aps.png" width="420" alt="IED and Access Points panel showing existing IED with one access point, and a form to add another"></div>

Enter the new access point name and click **Add Access Point**. Repeat for as many access points as you need, then click **Confirm** to save all changes.

### S-IED States

Entries in the S-IEDs column can appear in different states depending on whether functions have been assigned to them:

<div align="center"><img src="type-distributor/the-three-different-states-for-ied-ap.png" width="420" alt="S-IEDs list showing collapsed access point, expanded access point with logical devices, and IED with no access points"></div>

**Access points:**

| State | Appearance | Meaning |
|---|---|---|
| **Ready to receive** | Dashed border | Access point is waiting for functions — drag a function card here to assign it |
| **Assigned (collapsed)** | Solid border, arrow pointing right | At least one function has been assigned; click to expand and see the logical devices |
| **Assigned (expanded)** | Arrow pointing down, child items listed | The assigned logical devices are shown; click again to collapse |

**IEDs:**

| State | Appearance | Meaning |
|---|---|---|
| **No access points** | Dashed border, dimmed text | The IED has no access points configured yet — use the Add button to create one |

---

## Step 6 — Assign Functions to S-IEDs

With your IEDs and access points ready, the right column shows all the equipment functions defined for the applied bay type. Drag any function card from the right column and drop it onto an access point in the **S-IEDs** column. The plugin links all the logical nodes of that function to the chosen access point automatically.

<div align="center"><img src="type-distributor/assigned-functions-and-lnodes.png" width="900" alt="Full three-column view: SLD on the left, S-IEDs in the centre showing IED1 AP1 with assigned functions and IED1 AP2 and IED3 still empty, Bay Type on the right with the Protection function expanded"></div>

* Already-assigned functions are greyed out so you cannot accidentally assign the same function twice.

### Splitting LNodes Across Multiple IEDs / Access Points

You are not limited to assigning an entire function to a single IED. Expand a function in the right column to reveal its individual logical nodes (LNodes), then drag each LNode separately to any access point — including access points on different IEDs.

<div align="center"><img src="type-distributor/assign-lnodes-from-funcion-or-equipment-to-different-ieds.png" width="900" alt="S-IEDs column showing IED1 AP1 with PDIF 1 assigned and IED2 AP2 with PTOC 1 assigned, while the Protection function on the right shows both LNodes PDIF$12345 and PTOC$26842 greyed out"></div>

In the example above, the **Protection** function's LNodes (`PDIF$12345`, `PTOC$26842`) have been split across two different IEDs — `PDIF 1` landed on **IED1 – Access Point AP1** and `PTOC 1` on **IED2 – Access Point AP2**. Both LNodes appear greyed out on the right, confirming they are fully assigned.
