# Delphi VCL Class Hierarchy → TypeScript Equivalents

> **Scope**
> Keeps the *Delphi hierarchy layout* and maps the right-hand side to **TypeScript equivalents**
> using **browser DOM/Web APIs** and **Node.js APIs** where relevant. Many mappings are conceptual.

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
  - **TPersistent** | object (no direct analogue; use serialization patterns)
    - **TInterfacedPersistent** | object + TypeScript interfaces (structural typing)
    - **TStream** | Node.js stream.Readable/Writable or Web Streams API (ReadableStream/WritableStream)
      - **TCustomMemoryStream** | Uint8Array + DataView, or Node.js Buffer
        - **TMemoryStream** | Uint8Array/ArrayBuffer, or Node.js Buffer
      - **THandleStream** | Node.js fs.FileHandle + streams (fs.createReadStream/createWriteStream)
        - **TFileStream** | Node.js fs streams (fs.createReadStream/createWriteStream)
      - **TStringStream** | string + TextEncoder/TextDecoder, or Transform stream
    - **TStrings** | string[]
      - **TStringList** | string[] (optionally with helper methods)
    - **TCollection** | Array<T>
      - **TCollectionItem** | T (element) / object literal
    - **TComponent** | component pattern (e.g., custom class) / React component (conceptual)
      - **TApplication** | app entry (main module) / root component
      - **TDataModule** | service/module (singleton pattern / DI container)
      - **TTimer** | setTimeout / setInterval
      - **TImageList** | string[] (URLs) / HTMLImageElement[] (cache)

## Graphics

- **TObject** | object
  - **TPersistent** | object (no direct analogue; use serialization patterns)
    - **TGraphic** | HTMLImageElement / CanvasImageSource
      - **TBitmap** | HTMLCanvasElement / ImageData / Bitmap (OffscreenCanvas where available)
      - **TIcon** | favicon / HTMLImageElement / SVG
      - **TMetafile** | SVG (closest common web vector analogue)
      - **TWICImage** | HTMLImageElement (browser decoders)

## Controls

- **TObject** | object
  - **TPersistent** | object (no direct analogue; use serialization patterns)
    - **TComponent** | component pattern (e.g., custom class) / React component (conceptual)
      - **TControl** | HTMLElement (conceptual)

### Non-windowed Controls

- **TControl** | HTMLElement (conceptual)
  - **TGraphicControl** | Canvas/SVG elements (drawn UI)
    - **TLabel** | HTMLLabelElement / <label>
    - **TStaticText** | HTMLSpanElement / <span>
    - **TPaintBox** | HTMLCanvasElement
    - **TShape** | SVG shapes or Canvas drawing
    - **TBevel** | CSS border/box-shadow on a <div>
    - **TImage** | HTMLImageElement / <img>
    - **TSpeedButton** | HTMLButtonElement + CSS (toolbar button)

### Windowed Controls

- **TControl** | HTMLElement (conceptual)
  - **TWinControl** | HTMLElement (interactive/container)

#### Forms & Frames

- **TWinControl** | HTMLElement (interactive/container)
  - **TCustomForm** | HTMLDivElement as window/panel, or route/page component
    - **TForm** | HTMLFormElement (for form semantics) or page/window component
  - **TCustomFrame** | HTMLDivElement / component
    - **TFrame** | HTMLDivElement / component

#### Containers

- **TWinControl** | HTMLElement (interactive/container)
  - **TScrollingWinControl** | scrollable <div> (CSS overflow)
    - **TScrollBox** | scrollable <div> (overflow: auto)
    - **TCustomPanel** | HTMLDivElement
      - **TPanel** | HTMLDivElement
      - **TGroupBox** | HTMLFieldSetElement / <fieldset>

#### Standard Controls

- **TWinControl** | HTMLElement (interactive/container)
  - **TButtonControl** | HTMLButtonElement / input controls family
    - **TButton** | HTMLButtonElement
    - **TCheckBox** | HTMLInputElement (type='checkbox')
    - **TRadioButton** | HTMLInputElement (type='radio')

- **TWinControl** | HTMLElement (interactive/container)
  - **TCustomEdit** | HTMLInputElement / HTMLTextAreaElement
    - **TEdit** | HTMLInputElement (type='text')
    - **TMaskEdit** | HTMLInputElement (type='text') + masking library / inputmode/pattern
    - **TMemo** | HTMLTextAreaElement

- **TWinControl** | HTMLElement (interactive/container)
  - **TCustomComboBox** | HTMLSelectElement (or combobox component)
    - **TComboBox** | HTMLSelectElement (or combobox component)

- **TWinControl** | HTMLElement (interactive/container)
  - **TCustomListBox** | HTMLUListElement/<ul> (or <select multiple>)
    - **TListBox** | HTMLSelectElement (multiple) or <ul> list
    - **TCheckListBox** | <ul> with checkbox inputs, or table/list component

#### Advanced Controls

- **TWinControl** | HTMLElement (interactive/container)
  - **TCustomGrid** | HTMLTableElement / CSS grid / data-grid component
    - **TStringGrid** | HTMLTableElement / data-grid component
    - **TDrawGrid** | HTMLCanvasElement or custom-rendered grid

- **TWinControl** | HTMLElement (interactive/container)
  - **TCustomTabControl** | tabs component (custom)
    - **TTabControl** | tabs component (custom)
    - **TPageControl** | tabs component (custom)

- **TWinControl** | HTMLElement (interactive/container)
  - **TCustomStatusBar** | <footer> / status <div>
    - **TStatusBar** | <footer> / status <div>

- **TWinControl** | HTMLElement (interactive/container)
  - **TCustomToolBar** | toolbar <div> / <nav>
    - **TToolBar** | toolbar <div> / <nav>

- **TWinControl** | HTMLElement (interactive/container)
  - **TTreeView** | nested <ul> tree or tree component
  - **TListView** | HTMLTableElement / <ul> list / virtual list component
  - **TRichEdit** | contenteditable <div> (or rich-text editor library)
  - **TProgressBar** | HTMLProgressElement / <progress>
  - **TTrackBar** | HTMLInputElement (type='range')
  - **TUpDown** | HTMLInputElement (type='number')

---

## Notes

- This hierarchy is **VCL-only** (not FMX).
- Only *public, supported* classes are included.
- The full RTL/VCL contains **thousands** of classes; this file is intended as a readable,
  architectural reference rather than an exhaustive dump.

---
