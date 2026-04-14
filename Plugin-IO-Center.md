# IO Center Plugin

## When do I need "IO Center" and what can I do?

With the plugin IO Center you can map your physical inputs and outputs of your IED with logical nodes. It is based on the technical report IEC 61850-90-29.

## Overview — Main Interface
When opening the IO Center you will see:

![IO Center main interface](io-center/main-overview.png)


### 1. Selection of IED

With the IED selection you can select for which IED you want to do the linking of the logical ports. After selecting the IED you will see the data structure of the IED and the available LPs in the SCD file.

![IED selection dropdown](io-center/1-selection.png)

### Data Structure of IED

Based on your selected IED, you see the data structure of it. Here you will choose the needed data object you want to link to a logical port. You can also use the search bar above to find the data object faster.

![Data structure of IED](io-center/2-data-structure.png)

### Connect Area

In the middle is the "connect area". It is divided into three columns. After adding data objects, a logical conditioner and logical ports you will see them here in the related column. You also connect the elements here.

![Connect area](io-center/3-connect-area.png)

### Logical Physical Input/Output

From the opened SCD file all available logical ports will be listed here. It is also possible to add new LPs if needed. With the filter pills you can sort your LPs into input or output, linked or unlinked LPs. You can also use the search bar above to find the LP you need faster.

![Logical physical selector](io-center/4-logical-physical.png)

## Main Functions — Mapping / Assignment

To start linking your LPs with data objects or the other way around, the next sections explain how to add the elements and how the assignment is done.

### Adding a Data Object (DO)

You can add a data object by simply clicking on the element in the left sidebar. When selecting a data object you will see it in the first column. You can see your current selection of a data object also in the sidebar — it is marked with a check icon. In the first column you also see the name of your selected data object and the related logical node and logical device.

![Adding DO](io-center/adding-do-1.png)

If you want to select a new data object, just select a new one in the sidebar:
- Clicking on the data object adds it to your current selection.

It is always possible to remove a single data object from the column — just uncheck the icon in the sidebar or use the delete button when clicking on the element in the column.

### Adding a Logical Conditioner (LC)

To add an LC, click on the **add button** next to the middle column. A modal dialog will open to configure the LC.

You can choose from different logical conditioners: **LCDP**, **LCIV**, **LCBO**, and **LCBI**. Based on the selection it is possible to connect a specific number of DOs with LPs or the other way around.

If there is no LNode Type for the LC type available, it will be automatically created. If you want to create the LNode type yourself, you can use the template plugin in OpenSCD.

Based on the number in the input field **"LC Number"**, multiple LCs will be created. After clicking the **"Add"** button, all LCs will be placed in the second column.

You can delete or edit your LCs by clicking on them in the column. Please be aware that if you delete an LC element you will have to add it again.

### Adding a Logical Port (LP)

On the right side you can choose your LPs. Just like with data objects you can multi-select LPs by clicking on the checkbox. You will then see the selected LPs in the third column.

If you want to add a new LP, click the **"Add LP"** button. A modal dialog will open to configure the LP:

| Field | Description |
|---|---|
| **LP Type** | Choose from: `LPDI`, `LPDO`, `LPAI`, `LPAO` |
| **LP Name** | Custom name, or leave empty for auto-generated name |
| **LP Number** | Number of LPs to add at once |
| **LP Description** | Optional description |

After clicking the **"Add"** button the LP(s) will be added to the right sidebar.

You can delete or edit your LPs by clicking on them in the column.

### Start a New Linking / Assignment

When all elements (or parts of them) have been added, you can draw a line from element to element to make the connection between them. Once every element is connected the assignment is finished.

You will notice that a link icon is placed next to the LP name, and also next to the used data object. When hovering over the icon, it will show the names of the linked LPs or DOs.

