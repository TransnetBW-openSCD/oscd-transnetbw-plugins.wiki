# Auto Doc Plugin

## When do I need "Auto Doc" and what can I do?

The Auto Doc plugin lets you create, build, and export structured **documentation templates** for your IEC 61850 SCD project directly inside OpenSCD. You compose a template from typed content blocks — rich text, images, signal lists, static tables, network diagrams, and communication diagrams — and then export the finished document as a PDF (portrait or landscape A4).

Templates and all their content are saved inside the SCD file itself (under a `<Private type="AUTO_DOC">` section), so the documentation travels with the project file.

## Overview — Main Interface

When opening the Auto Doc plugin you will see the **Template Overview**, which lists all templates stored in the current SCD file.

<div align="center"><img src="auto-doc/overview.png" width="800" alt="Auto Doc template overview listing templates with name, description, and last-edited date"></div>

### 1. Template Overview

The overview table shows each template's **name**, **description**, and **last-edited date**. For every row you can:

- **Edit** — open the template in the builder.
- **Duplicate** — create a copy of the template.
- **Delete** — remove the template from the SCD.
- **Download PDF (portrait)** — export the template as a PDF immediately from the list.

At the top of the page there is an **Add template** button. Clicking it opens a menu with these options:

| Action | Description |
|---|---|
| **New** | Opens the template creation view. |
| **Import from** | Opens a file selector. Select any SCD file — its `AUTO_DOC` templates are merged into the current SCD. |

<div align="center"><img src="auto-doc/Add-template-options.png" width="420" alt="Add template menu with the options New and Import from"></div>

> **Note:** If the current SCD is configured as a *master template*, importing is disabled.

---

## Template Creation and Editing

After clicking **New Template** or opening an existing one you enter the template editor. At the top you can edit the template **title** and **description** (click the heading area — changes are auto-saved when you click outside).

The main area is the **Template Builder** — a vertical canvas of content blocks. Use the toolbar at the bottom of the canvas to add a new block. Available block types:

| Block Type | Description |
|---|---|
| **Text** | Rich text with headings, formatting, and XPath placeholders |
| **Image** | Uploaded image with size control |
| **Signal List** | Auto-generated IEC 61850 signal connection table |
| **Table** | Static configurable table with optional XPath placeholders |
| **Network Diagram** | Embedded network explorer diagram |
| **Communication Diagram** | Embedded communication explorer diagram |

Each block has **Move Up**, **Move Down**, **Duplicate**, and **Delete** controls in its wrapper.

To export the finished template click the **PDF button** in the top-right corner. A menu lets you choose **Portrait** or **Landscape** orientation.

<div align="center"><img src="auto-doc/when-having-a-template-open.png" width="800" alt="Template editor with a text block open and ADD ELEMENT toolbar at the bottom"></div>

<div align="center"><img src="auto-doc/generate-document.png" width="200" alt="Generate Document dropdown with Portrait PDF and Landscape PDF options"></div>

---

## Block Types

### 1. Text

The text block is a full WYSIWYG editor. Supported formatting:

- Headings: **H1**, **H2**, **H3**
- **Bold**, *Italic*, Underline
- Bullet lists and numbered lists
- Plain paragraphs

**XPath Placeholders** insert live data from the SCD file into the text. Click **Insert Placeholder** to insert a `{{ //default: }}` marker at the cursor and type your XPath inside it.

Examples of valid placeholders:

| Placeholder | Resolves to |
|---|---|
| `{{ //default:Substation/@name }}` | Name of the substation |
| `{{ //default:Bay[1]/@name }}` | Name of the first bay |

Click **Placeholder Help** for the full syntax guide.

<div align="center"><img src="auto-doc/text-modul.png" width="800" alt="Text block editor with heading buttons and formatting toolbar"></div>

### 2. Image

Upload any image file (PNG, JPG, SVG, etc.). Choose a display size:

| Size | Description |
|---|---|
| **Small** | Compact — suitable for logos or icons |
| **Medium** | Mid-sized — suitable for technical drawings |
| **Large** | Full-width — suitable for diagrams or screenshots |

A thumbnail preview is shown in the editor. The image is stored as base64 data inside the SCD file.

<div align="center"><img src="auto-doc/image-modul.png" width="800" alt="Image block with Browse button, image size dropdown, and uploaded image preview"></div>

### 3. Signal List

The signal list block automatically derives a table of IEC 61850 signal connections from the loaded SCD by walking the IED → AccessPoint → LDevice → LN → ExtRef → source DataSet hierarchy.

**Configuration:**

**Columns** — choose which SCD fields appear as columns in the output table. Drag rows to reorder them. For each column you can set:
- *Column header label* — the title shown in the PDF table header.
- *Filter value* — restricts rows to those matching this value for the column.

**Signal type** — filter signals by message type:

| Signal Type | Description |
|---|---|
| **GOOSE** | Generic Object Oriented Substation Events |
| **MMS / Report** | Manufacturing Message Specification reports |
| **Sampled Values** | Sampled analogue values |
| **Unknown** | Signals whose type could not be determined |

Use the **Select All** checkbox to quickly include or exclude all signal types.

<div align="center"><img src="auto-doc/signal-list.png" width="800" alt="Signal list block configuration with column selector and filter fields"></div>

<div align="center"><img src="auto-doc/excel-output-signal-list.png" width="800" alt="Excel-style output of a signal list with IEC 61850 signal connection data"></div>

### 4. Table

A static grid table. The number of columns (1–8) is chosen when the block is created. Rows are fixed at 2 (header + data row).

Click any cell to edit its content. Cells support the same **XPath placeholders** as the Text block — use **Insert Placeholder** and **Placeholder Help** in the toolbar.

<div align="center"><img src="auto-doc/table-modul.png" width="800" alt="Table block with placeholder and help buttons, showing a 4-column table with header and data row"></div>

### 5. Network Diagram

Embeds a read-only rendering of the **Network Explorer** diagram for the loaded SCD.

**Bay selection:**

| Mode | Behavior |
|---|---|
| **All bays** | Renders every bay in the SCD |
| **Bay selection** | Opens a dropdown — choose individual bays to include |

<div align="center"><img src="auto-doc/network-modul.png" width="600" alt="Network diagram block showing bay selection and a rendered network diagram"></div>

### 6. Communication Diagram

Embeds a read-only rendering of the **Communication Explorer** diagram. Provides detailed configuration for which IEDs and message types are shown.

**Bay selection** — same as the Network Diagram block.

**Message type rows** — define one or more filter rules. Each row has:

| Field | Description |
|---|---|
| **Enabled** | Toggle the rule on or off |
| **Message type** | GOOSE / MMS / Sampled Values / Unknown |
| **Source IED pattern** | Wildcard (`*PROT*`) or XPath filter to match the sending IED |
| **Target IED pattern** | Wildcard or XPath filter to match the receiving IED |

Click **Add row** to add more rules, or the remove button to delete one. Click **IED Pattern Help** for the full pattern syntax.

<div align="center"><img src="auto-doc/communication-modul.png" width="600" alt="Communication diagram block with bay selection, message type filter rows, display toggles, and rendered diagram"></div>

**Display toggles:**

| Toggle | Effect |
|---|---|
| **Show Legend** | Show/hide the colour legend |
| **Show Bay List** | Show/hide the bay list panel |
| **Show IED List** | Show/hide the IED list panel |

---

## PDF Export

The export renders each block into an A4 PDF:

| Block | PDF rendering |
|---|---|
| **Text** | Headings at scaled font sizes, inline bold/italic, lists, paragraph wrapping; placeholders resolved at export time |
| **Image** | Base64 image inserted at the chosen scale |
| **Signal List** | Multi-column auto-table generated from live SCD data |
| **Table** | Grid rendered as an auto-table; placeholders resolved at export time |
| **Network Diagram** | Diagram rendered offscreen and captured as an image |
| **Communication Diagram** | Diagram rendered offscreen; additionally writes colour-coded connection tables (GOOSE = green, MMS = blue, SV = red) |

Page overflow is handled automatically — new pages are inserted whenever the remaining space is insufficient.

---

## Importing and Exporting Templates

Templates can be shared between projects:

1. In the **Template Overview**, click **Import Template**.
2. Select the target SCD file.
3. All `AUTO_DOC` templates found in that file are merged into the currently loaded SCD.

To export a template for reuse, simply **Download PDF** or copy the SCD file which contains the template in its `<Private type="AUTO_DOC">` section.
