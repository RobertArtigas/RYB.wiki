# Delphi VCL Class Hierarchy (Modern – Delphi 12 Athens)

> **Scope**
> This document reflects the *modern VCL* class hierarchy as shipped with recent Delphi versions
> (Delphi 11/12). It focuses on the most commonly used RTL and VCL base classes and controls.
> Third-party components and deprecated legacy branches are intentionally excluded.

---

## Root

- **TObject** | Clarion CLASS (base; no universal TObject equivalent)

## Persistence & Infrastructure

- **TObject** | Clarion CLASS (base; no universal TObject equivalent)
  - **TPersistent** | No direct equivalent; use Clarion classes + persistence via INIClass / file I/O as needed
    - **TInterfacedPersistent** | No direct equivalent; Clarion interfaces are manual patterns (no COM-style base)
    - **TStream** | FILE / BINARY file I/O (STREAM/READ/WRITE) or FileManager for files
      - **TCustomMemoryStream** | In-memory buffer (BYTE/STRING buffer)
        - **TMemoryStream** | In-memory buffer (BYTE/STRING buffer)
      - **THandleStream** | OS handle-based I/O (WinAPI handle + file I/O routines)
        - **TFileStream** | FILE driver / BINARY file I/O
      - **TStringStream** | STRING buffer treated as a stream (STRING + file/string functions)
    - **TStrings** | QUEUE of STRINGs / list of strings
      - **TStringList** | QUEUE of STRINGs (sorted/searchable via code; or helper libs)
    - **TCollection** | QUEUE (records) as a collection
      - **TCollectionItem** | QUEUE record/row (one item)
    - **TComponent** | No direct equivalent; Clarion does not use a component ownership model (use classes/managers)
      - **TApplication** | APPLICATION/Frame (ABC: WindowManager over a FRAME/WINDOW)
      - **TDataModule** | MODULE/global data + FileManager/Data classes (ABC)
      - **TTimer** | ACCEPT loop EVENT:Timer / PROP:Timer
      - **TImageList** | ICON/IMAGE resources used in LIST/TREE (no single ImageList base class)

## Graphics

- **TObject** | Clarion CLASS (base; no universal TObject equivalent)
  - **TPersistent** | No direct equivalent; use Clarion classes + persistence via INIClass / file I/O as needed
    - **TGraphic** | IMAGE data/resource (BMP/ICO/EMF/PNG via runtime/support)
      - **TBitmap** | BITMAP/IMAGE resource
      - **TIcon** | ICON resource
      - **TMetafile** | EMF/WMF image resource (as supported)
      - **TWICImage** | WIC-supported image formats (closest: runtime image loader / external libs)

## Controls

- **TObject** | Clarion CLASS (base; no universal TObject equivalent)
  - **TPersistent** | No direct equivalent; use Clarion classes + persistence via INIClass / file I/O as needed
    - **TComponent** | No direct equivalent; Clarion does not use a component ownership model (use classes/managers)
      - **TControl** | WINDOW control (Clarion control on a WINDOW)

### Non-windowed Controls

- **TControl** | WINDOW control (Clarion control on a WINDOW)
  - **TGraphicControl** | Non-input visual controls: PROMPT/STRING/BOX/LINE/IMAGE
    - **TLabel** | PROMPT (label)
    - **TStaticText** | STRING or PROMPT
    - **TPaintBox** | REGION + custom drawing (WinAPI/GDI)
    - **TShape** | BOX/LINE/ELLIPSE/REGION
    - **TBevel** | PANEL/BOX/LINE styling
    - **TImage** | IMAGE control
    - **TSpeedButton** | BUTTON (flat/toolbar style)

### Windowed Controls

- **TControl** | WINDOW control (Clarion control on a WINDOW)
  - **TWinControl** | Interactive controls on a WINDOW (most Clarion controls)

#### Forms & Frames

- **TWinControl** | Interactive controls on a WINDOW (most Clarion controls)
  - **TCustomForm** | WINDOW + WindowManager (ABC)
    - **TForm** | WINDOW + WindowManager (ABC)
  - **TCustomFrame** | No direct equivalent; use child WINDOW/REGION, or embed procedure/template
    - **TFrame** | No direct equivalent; embed procedure/template or child WINDOW

#### Containers

- **TWinControl** | Interactive controls on a WINDOW (most Clarion controls)
  - **TScrollingWinControl** | WINDOW/REGION with scrollbars (PROP:HScroll/PROP:VScroll)
    - **TScrollBox** | REGION/WINDOW with scrollbars (PROP:HScroll/PROP:VScroll)
    - **TCustomPanel** | PANEL/GROUP/BOX container
      - **TPanel** | PANEL control (or GROUP/BOX)
      - **TGroupBox** | GROUP control (boxed group)

#### Standard Controls

- **TWinControl** | Interactive controls on a WINDOW (most Clarion controls)
  - **TButtonControl** | BUTTON-family controls
    - **TButton** | BUTTON
    - **TCheckBox** | CHECK
    - **TRadioButton** | RADIO

- **TWinControl** | Interactive controls on a WINDOW (most Clarion controls)
  - **TCustomEdit** | ENTRY/TEXT family
    - **TEdit** | ENTRY
    - **TMaskEdit** | ENTRY with PICTURE (input mask)
    - **TMemo** | TEXT

- **TWinControl** | Interactive controls on a WINDOW (most Clarion controls)
  - **TCustomComboBox** | COMBO
    - **TComboBox** | COMBO

- **TWinControl** | Interactive controls on a WINDOW (most Clarion controls)
  - **TCustomListBox** | LIST
    - **TListBox** | LIST
    - **TCheckListBox** | LIST with check column / checkboxes

#### Advanced Controls

- **TWinControl** | Interactive controls on a WINDOW (most Clarion controls)
  - **TCustomGrid** | LIST with columns; for data browsing use BrowseClass (ABC)
    - **TStringGrid** | LIST with columns (string grid behavior via code)
    - **TDrawGrid** | LIST/REGION with custom draw (or 3rd-party)

- **TWinControl** | Interactive controls on a WINDOW (most Clarion controls)
  - **TCustomTabControl** | SHEET/TAB
    - **TTabControl** | SHEET/TAB
    - **TPageControl** | SHEET with TABs (pages)

- **TWinControl** | Interactive controls on a WINDOW (most Clarion controls)
  - **TCustomStatusBar** | STATUS bar control
    - **TStatusBar** | STATUS bar control

- **TWinControl** | Interactive controls on a WINDOW (most Clarion controls)
  - **TCustomToolBar** | TOOLBAR
    - **TToolBar** | TOOLBAR

- **TWinControl** | Interactive controls on a WINDOW (most Clarion controls)
  - **TTreeView** | TREE
  - **TListView** | LIST (optionally with icons)
  - **TRichEdit** | TEXT (RTF via ActiveX/RichEdit control if needed)
  - **TProgressBar** | PROGRESS
  - **TTrackBar** | SLIDER
  - **TUpDown** | SPIN

---

## Notes

- This hierarchy is **VCL-only** (not FMX).
- Only *public, supported* classes are included.
- The full RTL/VCL contains **thousands** of classes; this file is intended as a readable,
  architectural reference rather than an exhaustive dump.

---
