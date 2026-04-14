# Type Designer Plugin

## When do I need "TypeDesigner" and what can I do?

The goal of TypeDesigner is to create templates — so-called types — of bays, functions, general and conducting equipment. LNode types can be created for import. You can create them in the template plugin in OpenSCD.

These types can be used when creating and planning a new substation.

For example in your workflow, you might use the same configuration for a specific bay. Instead of configuring it repeatedly, you could create a template with TypeDesigner, with elements like functions and equipment, and reuse it.

In the engineering process the TypeDesigner is used when specifying a substation or bay.

---

## Overview main interface

When opening the TypeDesigner you will see this interface after opening or creating an SCD file. Be aware that this is the only file format to work with TypeDesigner. It won't work with a SSD file.

### 1. Columns of types

To see your types there is a column where you see your already created types. You can navigate between bays, equipment, functions and LNode types. Be aware that not every type can be dragged into each column. For more information see chapters [Types](#types) and [Type References](#4-type-reference).

### 2. Type

Types can be identified by the symbol **⊕**. After adding a specific type you will see it in the related column. You can duplicate and delete by clicking the "more" icon.

When creating a new type it will be first *empty*, meaning it has no child elements underneath it. If you drag types from the other columns you can fill it. This will be explained in more detail later.

### 3. Add new Types

By clicking **+** at the bottom of the column you can add new types or export Function/LNode types. The import via **+** is explained further in the [Import section](#import-function-types-and-lnode-types).

### 4. Type Reference

Type References are created when types are dragged into a related column. It means that it is still connected to the original type. If you change something in the referenced type, the original type and all references get automatically updated. You can create type references as many times as you want. Keep in mind that if the type already has other type references underneath it, you will have the same structure in the type reference.

Type references can be identified by the **↗** symbol.

### 5. Sidebar

When clicking on a type, the sidebar will open. Here you can change the name or add a description, and do further configuration for the specific types.

---

## Types

### 1. Bay Types

If you add a bay type, it will be first empty. You can drag and drop general or conducting equipment and function types into the bay type columns. After dropping into the bay type, to see if it is a general or conducting equipment, the info icon will appear. In the sidebar you can change the bay type's name and add a description.

Bay types cannot be dragged anywhere.

### 2. Equipment Types

When adding an equipment type you first have to choose if it should be a general or conducting type. Then you can choose what kind of general or conducting equipment you want. In the sidebar you can change the name, add a description, and see the UUID.

The equipment type can only be dragged into the bay type.

### 3. Function Types

Function Types can be created in two ways. The first way is to import functions from an xsd file. The second way is to create a new function via the add button. The import will be explained later.

You can drag functions into equipment types or bay types.

> **Note:** If you drag a function into an equipment type it will be an ivy function.

### 4. LNode Type

LNode types are the only elements which can be created in the TypeDesigner. You can only add logical nodes by importing an xsd file. This will be explained later in the [Import section](#import-function-types-and-lnode-types). LNode types can only be created if you use the template plugin in OpenSCD.

LNode types can only be dragged into function types.

---

## Import function types and LNode types

You can import function types and LNode types. For that, click on the **+** button at the top of the column or the **+** button in the toolbar. You can then import all functions or LNode types by clicking the button **"Import all"**.

Here you can decide if you want to import the types from your local system or, if available, from CosMO(S). In the next step you choose a SSD file where your new functions or LNode types should be imported. After selecting the file, the import selection opens.

By clicking on **⊕** you can import only that specific function or LNode type. After the import you can change the name by clicking on the name in the list — it creates and saves a new file.
