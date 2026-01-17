# Delphi VCL Class Hierarchy → Django/Python Equivalents

> **Scope**
> Keeps the *Delphi hierarchy layout* and maps the right-hand side to **Python/Django equivalents**.
> Since Django is a web framework (not a desktop GUI), many entries are **conceptual mappings**
> to Django forms/views/templates and common Python stdlib types.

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
  - **TPersistent** | object + (de)serialization (dataclasses / pydantic / Django serializers)
    - **TInterfacedPersistent** | object + typing.Protocol / ABC + mixins
    - **TStream** | io.IOBase (file-like object)
      - **TCustomMemoryStream** | io.BytesIO
        - **TMemoryStream** | io.BytesIO
      - **THandleStream** | io.FileIO (fd-based) / os.fdopen
        - **TFileStream** | open() / io.BufferedReader/Writer
      - **TStringStream** | io.StringIO
    - **TStrings** | list[str]
      - **TStringList** | list[str] (or collections.UserList)
    - **TCollection** | list[T] / QuerySet (conceptual collection)
      - **TCollectionItem** | T (element) / Django model instance
    - **TComponent** | Django “pluggable app” or Python component via mixins/services (conceptual)
      - **TApplication** | Django project (settings.py + manage.py) / WSGI/ASGI entrypoint
      - **TDataModule** | Django app module (models.py/services.py) or reusable service class
      - **TTimer** | Celery beat / APScheduler / cron / background task queue (conceptual)
      - **TImageList** | staticfiles image assets / sprite sheet / icon set (conceptual)

## Graphics

- **TObject** | object
  - **TPersistent** | object + (de)serialization (dataclasses / pydantic / Django serializers)
    - **TGraphic** | Image object (Pillow Image) / static asset
      - **TBitmap** | PIL.Image (raster)
      - **TIcon** | favicon / static icon asset
      - **TMetafile** | SVG/static vector asset (closest on web)
      - **TWICImage** | Pillow Image / ImageField (storage)

## Controls

- **TObject** | object
  - **TPersistent** | object + (de)serialization (dataclasses / pydantic / Django serializers)
    - **TComponent** | Django “pluggable app” or Python component via mixins/services (conceptual)
      - **TControl** | Django template + HTML element (conceptual)

### Non-windowed Controls

- **TControl** | Django template + HTML element (conceptual)
  - **TGraphicControl** | template fragment / HTML+CSS (presentational)
    - **TLabel** | <label> in template
    - **TStaticText** | text node / <span>/<p> in template
    - **TPaintBox** | <canvas> (frontend) + view supplying data (conceptual)
    - **TShape** | CSS/SVG shapes (frontend)
    - **TBevel** | CSS border/box-shadow
    - **TImage** | <img> + ImageField/staticfiles
    - **TSpeedButton** | <button> styled (frontend)

### Windowed Controls

- **TControl** | Django template + HTML element (conceptual)
  - **TWinControl** | HTML container element + template/view logic

#### Forms & Frames

- **TWinControl** | HTML container element + template/view logic
  - **TCustomForm** | django.forms.Form (base) (conceptual)
    - **TForm** | django.forms.Form / ModelForm
  - **TCustomFrame** | template include/partial (component)
    - **TFrame** | template include/partial (component)

#### Containers

- **TWinControl** | HTML container element + template/view logic
  - **TScrollingWinControl** | scrollable div (frontend) + template
    - **TScrollBox** | scrollable div (frontend)
    - **TCustomPanel** | <div> panel + template include
      - **TPanel** | <div> panel (frontend)
      - **TGroupBox** | <fieldset> in templates

#### Standard Controls

- **TWinControl** | HTML container element + template/view logic
  - **TButtonControl** | <button>/<input> controls (frontend)
    - **TButton** | <button>
    - **TCheckBox** | BooleanField + CheckboxInput widget
    - **TRadioButton** | ChoiceField + RadioSelect widget

- **TWinControl** | HTML container element + template/view logic
  - **TCustomEdit** | CharField + TextInput/textarea widgets
    - **TEdit** | CharField + TextInput
    - **TMaskEdit** | CharField + TextInput + validator (RegexValidator) / JS masking
    - **TMemo** | CharField + Textarea

- **TWinControl** | HTML container element + template/view logic
  - **TCustomComboBox** | ChoiceField + Select widget
    - **TComboBox** | ChoiceField + Select widget

- **TWinControl** | HTML container element + template/view logic
  - **TCustomListBox** | MultipleChoiceField + SelectMultiple (or list UI)
    - **TListBox** | MultipleChoiceField + SelectMultiple
    - **TCheckListBox** | MultipleChoiceField + CheckboxSelectMultiple

#### Advanced Controls

- **TWinControl** | HTML container element + template/view logic
  - **TCustomGrid** | ListView + template table (or django-tables2)
    - **TStringGrid** | ListView + HTML table (or django-tables2)
    - **TDrawGrid** | custom template/JS grid (e.g., DataTables)

- **TWinControl** | HTML container element + template/view logic
  - **TCustomTabControl** | tabs UI in template (frontend)
    - **TTabControl** | tabs UI in template
    - **TPageControl** | tabs UI in template

- **TWinControl** | HTML container element + template/view logic
  - **TCustomStatusBar** | site footer/status bar in base template
    - **TStatusBar** | site footer/status bar

- **TWinControl** | HTML container element + template/view logic
  - **TCustomToolBar** | navbar/toolbar in template (e.g., Bootstrap navbar)
    - **TToolBar** | navbar/toolbar

- **TWinControl** | HTML container element + template/view logic
  - **TTreeView** | tree component in frontend (JS) + view providing JSON
  - **TListView** | django.views.generic.ListView
  - **TRichEdit** | Rich text editor widget (e.g., django-ckeditor)
  - **TProgressBar** | progress UI (frontend) + backend status endpoint
  - **TTrackBar** | <input type='range'> (frontend)
  - **TUpDown** | IntegerField + NumberInput (spinner)

---

## Notes

- This hierarchy is **VCL-only** (not FMX).
- Only *public, supported* classes are included.
- The full RTL/VCL contains **thousands** of classes; this file is intended as a readable,
  architectural reference rather than an exhaustive dump.

---
