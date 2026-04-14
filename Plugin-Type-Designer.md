# Type Designer Plugin

## When do I need "TypeDesigner" and what can I do?

The goal of TypeDesigner is to create templates — so-called types — of bays, functions, general and conducting equipment. LNode types can be imported. You can work with types in the TypeDesigner plugin in OpenSCD.

These types can be used when creating and planning a new substation.

For example in your workflow, you might use the same configuration for a specific bay. Instead of configuring it repeatedly, you could create a template with TypeDesigner, with elements like functions and equipment, and reuse it.

In the engineering process the TypeDesigner is used when specifying a substation or bay.

---

## Overview main interface

When opening the TypeDesigner you will see this interface after opening or creating an SCD file. Be aware that this is the only file format to work with TypeDesigner. It won't work with a SSD file.

![Overview of the Type Designer interface](type-designer/overview.png)

The interface is divided into four columns: **Bay Types**, **Equipment Types**, **Function Types**, and **LN Types**. Each column has a search field at the top and an add control at the bottom.

### 1. Columns of types

Each column shows the types already present in the open SCD file. Be aware that not every type can be dragged into each column. For more information see chapters [Types](#types) and [Type References](#4-type-reference).

### 2. Type

Types are identified by a filled diamond symbol (♦). After adding a specific type you will see it in the related column. You can duplicate or delete a type by clicking the three-dot **"more"** icon on the right side of the item.

![Type symbol and more menu](type-designer/type-more.png)

When a type is first created it will be *empty*, meaning it has no child elements underneath it. Child elements can be added by dragging types from other columns into it. This is explained in more detail in the [Types](#types) section.

![Empty vs. filled bay type](type-designer/empty-filled-bay-type.png)

### 3. Add new Types

By filling in the name field at the bottom of a column and clicking **Add**, you can create new types. Newly created types have no children.

### 4. Type Reference

Type References are created when types are dragged into a related column. A type reference is still connected to the original type — if you change something in the original type, all references are automatically updated. You can create as many type references as you want. Keep in mind that any child elements already present on the referenced type will appear in the reference as well.

Type references are identified by a hollow diamond symbol (◇).

![Reference symbol example](type-designer/reference-symbole-example.png)

### 5. Sidebar

Clicking on a type opens the sidebar. Here you can edit the name, add a description, and perform further configuration depending on the type.

![Sidebar showing edit panel for a function type](type-designer/sidebar.png)

---

## Types

### 1. Bay Types

If you add a bay type it will initially be empty. You can drag and drop equipment types and function types into a bay type. After dropping a type into a bay, a badge indicates whether it is a general or conducting equipment reference. In the sidebar you can change the bay type's name and add a description.

Bay types cannot be dragged into other columns.

![Bay types column with expanded bay showing references](type-designer/bay-types.png)

### 2. Equipment Types

When adding an equipment type you first choose whether it should be a **General Equipment (GenEq)** or **Conducting Equipment (CondEq)** type.

![Choosing between GenEq and CondEq](type-designer/choosing-general-equipment.png)

After selecting the category, choose the specific equipment kind from the dropdown list.

- **GenEq** examples: Filters, Valves, Auxiliary Power Network

  ![Select general equipment type](type-designer/select-general-equipment-type.png)

- **CondEq** examples: Circuit Breaker, Disconnector or Earth Switch, Current Transformer, Voltage Transformer, Neutral Resistor, and many more

  ![Select conducting equipment type](type-designer/select-conducting-equipment-type.png)

In the sidebar you can change the name, add a description, and see the UUID.

Equipment types can only be dragged into bay types.

### 3. Function Types

Function types can be created in two ways:
1. By importing functions from a SSD file (see [Import](#import-function-types-and-lnode-types)).
2. By typing a name into the input field at the bottom and clicking **Add**.

Function types can be dragged into equipment types or bay types.

> **Note:** If you drag a function type into an equipment type, it will be tagged as an equipment function (**EQ**), indicating it is bound to that equipment context.

![Function dragged into equipment type receives EQ tag](type-designer/consider-function-will-be-eq-function.png)

### 4. LNode Type

LNode types are imported from a SSD file rather than created manually within TypeDesigner. This is explained in the [Import section](#import-function-types-and-lnode-types). LNode types can only be created if you use the template plugin in OpenSCD.

LNode types can only be dragged into function types.

---

## Import function types and LNode types

You can import bay types, equipment types, function types, and LNode types from a local SSD file. Click **IMPORT MENU** in the top-right toolbar and then click **Load from local** to open a file picker.

![Import menu with Load from local button](type-designer/import-a-local-file.png)

After selecting a SSD file, the import view opens. The header shows the name of the currently selected import file. Each column now displays the types found in that file above a divider, and your current types below it.

![View of imported types ready to be selected](type-designer/view-of-the-imported-types.png)

You can filter the import view using the **All / Add / Update** tabs:
- **All** — shows every type from the import file.
- **Add** — shows only types that do not yet exist in your SCD file.
- **Update** — shows only types that already exist but differ from the import file version.

To import a single type, click the download icon (⊙) next to it.

![Import specific symbol (download icon)](type-designer/import-specific-symbold.png)

To import all types in a column at once, click the **Import and update all** button at the bottom of the import section in that column.
