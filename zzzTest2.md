# Delphi VCL Class Hierarchy → Python (Tkinter) Equivalents

> **Scope**
> This keeps the *Delphi hierarchy layout* but substitutes the right-hand side with the **closest Tkinter/Python equivalent**.
> Tkinter does not mirror VCL’s inheritance structure, so many entries are **conceptual mappings**.

---

# Delphi VCL Class Hierarchy (Modern – Delphi 12 Athens)

> **Scope**
> This document reflects the *modern VCL* class hierarchy as shipped with recent Delphi versions
> (Delphi 11/12). It focuses on the most commonly used RTL and VCL base classes and controls.
> Third-party components and deprecated legacy branches are intentionally excluded.

---

## Root

- **TObject** | object

## Persistence & Infrastructure

- **TObject** | object
  - **TPersistent** | object (no TPersistent analogue)
    - **TInterfacedPersistent** | object (interfaces via protocols/ABCs)
    - **TStream** | io.IOBase / file-like object
      - **TCustomMemoryStream** | io.BytesIO
        - **TMemoryStream** | io.BytesIO
      - **THandleStream** | os-level file descriptor wrapped by open() / io.FileIO
        - **TFileStream** | open() / io.FileIO
      - **TStringStream** | io.StringIO
    - **TStrings** | list[str]
      - **TStringList** | list[str] (or collections.UserList)
    - **TCollection** | list[dict]/list[object]
      - **TCollectionItem** | object/dict (one item)
    - **TComponent** | tkinter.Misc (common base mixin for many widgets)
      - **TApplication** | tkinter.Tk (root app)
      - **TDataModule** | plain Python module/class (service container)
      - **TTimer** | after() callback (tkinter widget.after)
      - **TImageList** | tkinter.PhotoImage list/cache (or PIL ImageTk)

## Graphics

- **TObject** | object
  - **TPersistent** | object (no TPersistent analogue)
    - **TGraphic** | tkinter.PhotoImage / PIL Image
      - **TBitmap** | tkinter.PhotoImage (PNG/GIF) or PIL Image
      - **TIcon** | wm_iconphoto / iconbitmap (platform dependent)
      - **TMetafile** | — (no native WMF/EMF; use PIL/other libs)
      - **TWICImage** | PIL Image (Pillow) / ImageTk.PhotoImage

## Controls

- **TObject** | object
  - **TPersistent** | object (no TPersistent analogue)
    - **TComponent** | tkinter.Misc (common base mixin for many widgets)
      - **TControl** | tkinter.Widget (conceptual)

### Non-windowed Controls

- **TControl** | tkinter.Widget (conceptual)
  - **TGraphicControl** | tkinter.Canvas items (drawn shapes/text/images)
    - **TLabel** | tkinter.Label
    - **TStaticText** | tkinter.Label
    - **TPaintBox** | tkinter.Canvas
    - **TShape** | tkinter.Canvas (rectangle/oval/line)
    - **TBevel** | tkinter.Frame with relief (sunken/raised)
    - **TImage** | tkinter.Label (image=PhotoImage) or Canvas image
    - **TSpeedButton** | tkinter.Button (flat relief)

### Windowed Controls

- **TControl** | tkinter.Widget (conceptual)
  - **TWinControl** | tkinter.Widget (interactive container/widgets)

#### Forms & Frames

- **TWinControl** | tkinter.Widget (interactive container/widgets)
  - **TCustomForm** | tkinter.Toplevel (window)
    - **TForm** | tkinter.Toplevel (or Tk for main form)
  - **TCustomFrame** | tkinter.Frame
    - **TFrame** | tkinter.Frame

#### Containers

- **TWinControl** | tkinter.Widget (interactive container/widgets)
  - **TScrollingWinControl** | Frame + Scrollbar + Canvas pattern
    - **TScrollBox** | Canvas + Scrollbar (scrollable frame pattern)
    - **TCustomPanel** | tkinter.Frame
      - **TPanel** | tkinter.Frame
      - **TGroupBox** | tkinter.LabelFrame

#### Standard Controls

- **TWinControl** | tkinter.Widget (interactive container/widgets)
  - **TButtonControl** | tkinter.Button family
    - **TButton** | tkinter.Button
    - **TCheckBox** | tkinter.Checkbutton
    - **TRadioButton** | tkinter.Radiobutton

- **TWinControl** | tkinter.Widget (interactive container/widgets)
  - **TCustomEdit** | tkinter.Entry/Text
    - **TEdit** | tkinter.Entry
    - **TMaskEdit** | tkinter.Entry + validation (validatecommand)
    - **TMemo** | tkinter.Text

- **TWinControl** | tkinter.Widget (interactive container/widgets)
  - **TCustomComboBox** | ttk.Combobox
    - **TComboBox** | ttk.Combobox

- **TWinControl** | tkinter.Widget (interactive container/widgets)
  - **TCustomListBox** | tkinter.Listbox
    - **TListBox** | tkinter.Listbox
    - **TCheckListBox** | Listbox + check variables (custom) / ttk.Treeview w/ images

#### Advanced Controls

- **TWinControl** | tkinter.Widget (interactive container/widgets)
  - **TCustomGrid** | ttk.Treeview (table-like)
    - **TStringGrid** | ttk.Treeview (table-like)
    - **TDrawGrid** | tkinter.Canvas (custom draw) or Treeview w/ tags

- **TWinControl** | tkinter.Widget (interactive container/widgets)
  - **TCustomTabControl** | ttk.Notebook
    - **TTabControl** | ttk.Notebook
    - **TPageControl** | ttk.Notebook

- **TWinControl** | tkinter.Widget (interactive container/widgets)
  - **TCustomStatusBar** | tkinter.Frame + Label (status bar pattern)
    - **TStatusBar** | tkinter.Frame + Label (status bar pattern)

- **TWinControl** | tkinter.Widget (interactive container/widgets)
  - **TCustomToolBar** | tkinter.Frame (toolbar)
    - **TToolBar** | tkinter.Frame (toolbar)

- **TWinControl** | tkinter.Widget (interactive container/widgets)
  - **TTreeView** | ttk.Treeview
  - **TListView** | ttk.Treeview (columns)
  - **TRichEdit** | tkinter.Text (rich text via tags; no full RTF)
  - **TProgressBar** | ttk.Progressbar
  - **TTrackBar** | tkinter.Scale
  - **TUpDown** | tkinter.Spinbox

---

## Notes

- This hierarchy is **VCL-only** (not FMX).
- Only *public, supported* classes are included.
- The full RTL/VCL contains **thousands** of classes; this file is intended as a readable,
  architectural reference rather than an exhaustive dump.

---
