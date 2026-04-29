# Type Designer Plugin

## When do I need "TypeDesigner" and what can I do?

The goal of TypeDesigner is to create templates — so-called types — of bays, functions, general and conducting equipment. LNode types can be imported. You can work with types in the TypeDesigner plugin in OpenSCD.

These types can be used when creating and planning a new substation.

For example in your workflow, you might use the same configuration for a specific bay. Instead of configuring it repeatedly, you could create a template with TypeDesigner, with elements like functions and equipment, and reuse it.

In the engineering process the TypeDesigner is used when specifying a substation or bay.

---

## Overview main interface

When opening the TypeDesigner you will see this interface after opening or creating an SSD file. Be aware that this is the only file format to work with TypeDesigner. It won't work with a SCD file.

<div align="center"><img src="type-designer/overview.png" width="800" alt="Overview of the Type Designer interface"></div>

The interface is divided into four columns: **Bay Types**, **Equipment Types**, **Function Types**, and **LN Types**. Each column has a search field at the top and an add control at the bottom.

### 1. Columns of types

Each column shows the types already present in the open SSD file. Be aware that not every type can be dragged into each column. For more information see chapters [Types](#types) and [Type References](#4-type-reference).

### 2. Type

Types are identified by a filled diamond symbol (♦). After adding a specific type you will see it in the related column. You can duplicate or delete a type by clicking the three-dot **"more"** icon on the right side of the item.

<div align="center"><img src="type-designer/type-more.png" width="400" alt="Type item with more menu showing Duplicate and Delete options"></div>

When a type is created for the first time, it will be *empty*, meaning that it has no child elements under it. Child elements can be added by dragging types from other columns into it. This is explained in more detail in the [Types](#types) section.

<div align="center"><img src="type-designer/empty-filled-bay-type.png" width="600" alt="Empty bay type (Bay_1) vs filled bay type (Bay_2) with references"></div>

### 3. Add new Types

By filling in the name field at the bottom of a column and clicking **Add**, you can create new types. Newly created types have no children.

### 4. Type Reference

Type References are created when types are dragged into a related column. A type reference is still connected to the original type — if you change something in the original type, all references are automatically updated. You can create as many type references as you want. Keep in mind that any child elements already present on the referenced type will appear in the reference as well.

Type references are identified by a hollow diamond symbol (◇).

<img src="type-designer/reference-symbole-example.png" width="60" alt="Hollow diamond reference symbol">

### 5. Sidebar

Clicking on a type opens the sidebar. Here you can edit the name, add a description, and perform further configuration depending on the type.

<div align="center"><img src="type-designer/sidebar.png" width="500" alt="Sidebar showing edit panel for a function type"></div>

---

## Types

### 1. Bay Types

If you add a bay type it will initially be empty. You can drag and drop equipment types and function types into a bay type. After dropping a type into a bay, a badge indicates whether it is a general function or equipment type reference. In the sidebar you can change the bay type's name and add a description.

* Bay types cannot be dragged into other columns.

<div align="center"><img src="type-designer/bay-types.png" width="280" alt="Bay Types column with expanded bay showing child references"></div>

### 2. Equipment Types

When adding an equipment type you first choose whether it is a **General Equipment (GenEq)** or **Conducting Equipment (CondEq)** type.

<div align="center"><img src="type-designer/choosing-general-equipment.png" width="300" alt="Dropdown to choose between GenEq and CondEq"></div>

After selecting the category, choose the specific equipment kind from the dropdown list.

- **GenEq** examples: Filters, Valves, Auxiliary Power Network

  <div align="center"><img src="type-designer/select-general-equipment-type.png" width="300" alt="GenEq dropdown showing Filters, Valves, Auxiliary Power Network"></div>

- **CondEq** examples: Circuit Breaker, Disconnector or Earth Switch, Current Transformer, Voltage Transformer, Neutral Resistor, and many more

  <div align="center"><img src="type-designer/select-conducting-equipment-type.png" width="280" alt="CondEq dropdown listing Circuit Breaker, Disconnector, Transformers and more"></div>

In the sidebar you can change the name, add a description, and see the UUID.

* Equipment types can only be dragged into bay types.

### 3. Function Types

Function types can be created in two ways:
1. By importing functions from a SSD file (see [Import](#import-function-types-and-lnode-types)).
2. By typing a name into the input field at the bottom and clicking **Add**.

* Function types can be dragged into equipment types or bay types.

> **Note:** If you drag a function type into an equipment type, it will be tagged as an equipment function (**EqFn**), indicating it is bound to that equipment context.


<div align="center"><img src="type-designer/consider-function-will-be-eq-function.png" width="600" alt="Function reference inside an equipment type receives EQ badge"></div>

### 4. LNode Type

LNode types are typically imported from an SSD file rather than creating them manually within the TypeDesigner. This is explained in the [Import section](#import-function-types-and-lnode-types). LNode types can only be created if you use the template plugin in OpenSCD.

* LNode types can only be dragged into function types.

---

## Import function types and LNode types

You can import bay types, equipment types, function types, and LNode types from a local SSD file. Click **IMPORT MENU** in the top-right toolbar and then click **Load from local** to open a file picker.

<div align="center"><img src="type-designer/import-a-local-file.png" width="420" alt="Import menu toolbar with Load from local button"></div>

After selecting an SSD file, the import view opens. The header shows the name of the currently selected import file. Each column now displays the types found in that file above a divider, and your current types below it.

<div align="center"><img src="type-designer/view-of-the-imported-types.png" width="800" alt="All four columns showing importable types above current types"></div>

You can filter the import view using the **All / Add / Update** tabs:
- **All** — shows every type from the import file.
- **Add** — shows only types that do not exist yet in your SCD file.
- **Update** — shows only types that already exist but differ from the import file version.

To import a single type, click the download icon (⊙) next to it.

<img src="type-designer/import-specific-symbold.png" width="60" alt="Download icon to import a single type">

To import all types in a column at once, click the **Import and update all** button at the bottom of the import section in that column.
