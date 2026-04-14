# IO Center Plugin

## When do I need "IO Center" and what can I do?

With the plugin IO Center you can map your physical inputs and outputs of your IED with logical nodes. It is based on the technical report IEC 61850-90-29.

## Overview — Main Interface
When opening the IO Center you will see:

![IO Center main interface](io-center/main-overview.png)


### 1. Selection of IED

With the IED selection you can select for which IED you want to do the linking of the logical ports. After selecting the IED you will see the data structure of the IED and the available LPs in the SCD file.

<img src="io-center/1-selection.png" width="320" alt="IED selection dropdown">

### Data Structure of IED

Based on your selected IED, you see the data structure of it. Here you will choose the needed data object you want to link to a logical port. You can also use the search bar above to find the data object faster.

<img src="io-center/2-data-structure.png" width="320" alt="Data structure of IED">

### Connect Area

In the middle is the "connect area". It is divided into three columns. After adding data objects, a logical conditioner and logical ports you will see them here in the related column. You also connect the elements here.

![Connect area](io-center/3-connect-area.png)

### Logical Physical Input/Output

From the opened SCD file all available logical ports will be listed here. It is also possible to add new LPs if needed. With the filter pills you can sort your LPs into input or output, linked or unlinked LPs. You can also use the search bar above to find the LP you need faster.

<img src="io-center/4-logical-physical.png" width="320" alt="Logical physical selector">

## Main Functions — Mapping / Assignment

To start linking your LPs with data objects or the other way around, the next sections explain how to add the elements and how the assignment is done.

### Adding a Data Object (DO)

You can add a data object by simply clicking on the element in the left sidebar. When selecting a data object you will see it in the first column. You can see your current selection of a data object also in the sidebar — it is marked with a check icon. In the first column you also see the name of your selected data object and the related logical node and logical device.

![Adding DO](io-center/adding-do-1.png)

If you want to select a new data object, just select a new one in the sidebar:
- Clicking on the data object adds it to your current selection.

It is always possible to remove a single data object from the column — just uncheck the icon in the sidebar or use the delete button when clicking on the element in the column.

### Adding a Logical Conditioner (LC)

To add an LC, click the **"Add a logical conditioner"** button in the Logical selector panel on the right side. Make sure the **Conditioner** tab is active.

<img src="io-center/add-lc-1.png" width="320" alt="Logical selector — Conditioner tab with add button">

A modal dialog will open to configure the LC:

<img src="io-center/add-lc-2-dialog.png" width="420" alt="Add logical conditioner dialog">

| Field | Description |
|---|---|
| **Logical conditioner class** | Choose from: `LCBI`, `LCBO`, `LCDP`, `LCIV` |
| **Prefix** | Optional prefix for the generated LC name |
| **Desc** | Optional description |
| **Number of Logical Conditioners to create** | How many LCs to add at once |

**Step 1 — Select a class:** Open the dropdown to pick a logical conditioner class. Available classes are **LCBI**, **LCBO**, and **LCDP** (and **LCIV** where present). **Step 2 — Missing LNodeType warning:** If the selected class has no matching LNodeType in the SCD file, a warning is shown. The type will be created automatically, or you can create it manually using the Template Plugin in OpenSCD.

<table><tr>
<td><img src="io-center/add-lc-3-dialog-lc-selection.png" width="360" alt="LC class dropdown open"><br><em>Step 1 — Select a conditioner class</em></td>
<td><img src="io-center/add-lc-4-dialog-missing-lcbo-type.png" width="360" alt="Missing LCBO LNodeType warning"><br><em>Step 2 — Warning when LNodeType is missing</em></td>
</tr></table>

**Step 3 — Set the number:** Adjust the number spinner to create multiple LCs in one step (e.g., enter `3` to add three LCs at once).

<img src="io-center/add-lc-5-dialog-set-number-of-lcs.png" width="480" alt="Set number of LCs to create">

After clicking **"Add"**, all new LCs appear in the **Logical Conditioners** column, and the Logical selector highlights the newly added entry with a check mark.

<img src="io-center/add-lc-6-overview-and-adding-it.png" width="620" alt="LC added — overview and selector">

You can remove an LC by clicking the **×** button on its card in the column. Please be aware that deleting an LC removes all its connections and it will need to be added again.

### Adding a Logical Port (LP)

On the right side, switch to the **Physical** tab in the Logical selector. Existing LPs from the SCD file are listed there, grouped by type (LPDO, LPDI, LPAI, LPAO). Use the **All / Linked / Unlinked** filter to narrow the list and the search bar to find a specific LP quickly. Click on an LP to add it to the **Logical Physicals** column.

To add a new LP, click the **"Add a logical physical"** button. A modal dialog opens where you can configure the new LP:

<table><tr>
<td><img src="io-center/add-lp-1.png" width="360" alt="Logical selector — Physical tab with add button and LP list"><br><em>Physical tab — LP list and add button</em></td>
<td><img src="io-center/add-lp-2-dialog.png" width="360" alt="Add logical physical dialog"><br><em>Add logical physical dialog</em></td>
</tr></table>

| Field | Description |
|---|---|
| **Logical physical class** | Choose from: `LPDI`, `LPDO`, `LPAI`, `LPAO` |
| **Prefix** | Optional prefix for the generated LP name |
| **Desc** | Optional description |
| **Number of Logical Physicals to create** | How many LPs to add at once |

After clicking **"Add"**, the new LP(s) appear in the right sidebar and can be selected for placement in the connect area.

You can remove an LP by clicking the **×** button on its card in the column.

### Start a New Linking / Assignment

When all elements (DO, LC, LP) have been added to the connect area, draw a connection by clicking and dragging from the **output port** (right dot •) of one card to the **input port** (left dot •) of the next card. A green line indicates a successful connection.

The example below shows a complete chain: **Loc** (Data Object) → **LCBI-1** (Logical Conditioner) → **LPDI-1** (Logical Physical).

![Connected elements — create link](io-center/create-link.png)

Once all elements are connected the assignment is finished. The Logical selector marks linked LPs with a **"Linked"** badge. You can switch to the **Linked** filter in the selector to see only connected LPs at a glance.

