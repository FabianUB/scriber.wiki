# Scriber PDF Reference

## Document Settings

### Document Context (`pdf.document`)
- **output_path** (*str, required*) – Filesystem path where the rendered PDF is written.
- **size** (*str*, default `"A4"`) – Page size token; currently supports `"A4"` (additional variants can be added later).
- **margin** (*int*, default `32`) – Page margin in points applied on all sides.
- **theme** (*str | Theme | None*, default `"default"`) – Theme token or `Theme` instance; custom themes can override spacing, typography, and colors.
- **settings** (*Settings | dict | None*) – Pre-built `Settings` object or dict of overrides (e.g., change separators or date formats).
- **currency** (*str | None*) – Shorthand to override `settings.currency_symbol`.
- **decimal** (*str | None*) – Shorthand to override `settings.decimal_separator`.
- **thousands** (*str | None*) – Shorthand to override `settings.thousands_separator`.
- **decimals** (*int | None*) – Shorthand to override `settings.number_decimals`.
- **font** (*str | None*) – Overrides the base font for the active theme.
- **header** (*str | callable | None*) – Static text or callable invoked per page to draw a header.
- **header_align** (*str*, default `"left"`) – Alignment token for header content: `left`, `center`, or `right`.
- **footer** (*str | callable | None*) – Static text or callable invoked per page to draw a footer.
- **page_numbers** (*str | bool | None*, default `"xofy"`) – Controls automatic page numbering: `"x"`, `"xofy"`, or `False` to disable.

### Runtime Settings (`Settings` dataclass)
- **currency_symbol** (default `$`)
- **decimal_separator** (default `.`)
- **thousands_separator** (default `,`)
- **number_decimals** (default `2`)
- **percent_decimals** (default `1`)
- **date_format** (default `%Y-%m-%d`)
- **datetime_format** (default `%Y-%m-%d %H:%M`)

### Spacing and Size Tokens
- Spacing tokens available across components: `xs (4pt)`, `sm (8pt)`, `md (12pt)`, `lg (16pt)`, `xl (24pt)`, `2xl (32pt)`.
- Control-size tokens: `sm (~8pt paddings)`, `md (~12pt)`, `lg (~16pt)`; numeric values map to the nearest token.
- Numeric values are accepted anywhere a token is supported. Invalid tokens raise a warning and fall back to `md`.

```python
from scriber import pdf, ui

with pdf.document(
    "report.pdf",
    size="A4",
    margin=48,
    currency="€",
    header="Quarterly Performance",
    header_align="center",
    footer="Confidential",
    page_numbers="xofy",
):
    ui.text("Document body begins here.")
```

## Components

Wrap each snippet inside an active `with pdf.document(...):` context as shown above to produce output.

### Containers

#### Row

`row(gap=None, justify="start", equal=False, grow=None, **props)`
- Horizontal container that lays out children left-to-right.
- **gap** (*spacing token | float | None*) – Space between children; defaults to theme spacing `md`.
- **justify** (*str*) – Horizontal distribution: `start`, `center`, or `end`.
- **equal** (*bool*) – When `True`, children share available width equally.
- **grow** (*int | None*) – Optional growth weight when the row itself sits inside another flex layout.
- `**props` – Additional keyword arguments stored on the node for renderer extensions.

```python
from scriber import ui

with ui.row(gap="lg", justify="center"):
    ui.text("Left cell")
    ui.text("Right cell")
```

#### Column

`column(gap=None, grow=None, **props)`
- Vertical stacking container.
- **gap** (*spacing token | float | None*) – Space between children; defaults to `md`.
- **grow** (*int | None*) – Optional growth weight when nested inside rows.
- `**props` – Additional keyword arguments stored on the node for renderer extensions.

```python
from scriber import ui

with ui.column(gap="sm"):
    ui.text("Line one")
    ui.text("Line two")
```

#### Card

`card(padding=None, grow=None, radius=None, **props)`
- Card container that applies padding and optional corner radius to its content.
- **padding** (*spacing token | float | None*) – Inner padding; defaults to `lg`.
- **grow** (*int | None*) – Optional growth weight in parent layouts.
- **radius** (*spacing token | float | None*) – Corner radius override.
- `**props` – Additional keyword arguments stored on the node for renderer extensions.

```python
from scriber import ui

with ui.card(padding="lg"):
    ui.h2("Card Title")
    ui.text("Supporting content goes here.")
```

### Typography & Numbers

#### Text

`text(content, muted=False, **props)`
- Paragraph text element with theme-aware styling.
- **content** (*str*) – Text to display.
- **muted** (*bool*) – When `True`, uses the theme muted color (`variant="muted"`).
- **variant** (*str, optional via `props`*) – Override the text variant (e.g., `"body"`, `"muted"`).
- `**props` – Additional keyword arguments passed to the underlying `TextNode`.

```python
from scriber import ui

ui.text("Standard paragraph text")
ui.text("Muted helper copy", muted=True)
```

#### Headings (`h1`/`h2`/`h3`)

`h1(content, **props)`, `h2(content, **props)`, `h3(content, **props)`
- Heading variants mapped to theme typography tokens.
- **content** (*str*) – Heading text.
- `**props` – Additional keyword arguments passed to the underlying `TextNode`.

```python
from scriber import ui

ui.h1("Primary Heading")
ui.h2("Section Heading")
ui.h3("Subsection Heading")
```

#### Number

`number(value, kind="decimal", decimals=None, prefix=None, suffix=None, **props)`
- Renders a numeric value using document formatting rules.
- **value** (*Any*) – Number or string to format.
- **kind** (*str*) – One of `decimal`, `currency`, `percent`, `int`, `thousands` (defaults to `decimal`).
- **decimals** (*int | None*) – Override decimal precision for `decimal`, `currency`, or `percent` kinds.
- **prefix** / **suffix** (*str | None*) – Strings to prepend/append to the formatted value.
- `**props` – Additional keyword arguments passed to the underlying `TextNode`.

```python
from scriber import ui

ui.number(1_234.567, kind="currency")
ui.number(0.823, kind="percent", suffix=" of goal")
```

### UI Elements

#### Badge

`badge(content, variant="default", **props)`
- Pill-style badge for short labels.
- **content** (*str*) – Badge text.
- **variant** (*str*) – Visual variant token; defaults to `default`.
- `**props` – Additional keyword arguments stored on the node.

```python
from scriber import ui

ui.badge("Active", variant="success")
```

#### Button

`button(content, variant="primary", **props)`
- Action button element.
- **content** (*str*) – Button label.
- **variant** (*str*) – Variant token such as `primary`, `secondary`, etc.
- `**props` – Additional keyword arguments stored on the node.

```python
from scriber import ui

ui.button("Download Report", variant="secondary")
```

### Layout & Spacing

#### Separator

`separator(thickness=None, color=None, style=None, margin=None, margin_top=None, margin_bottom=None, **props)`
- Horizontal rule used to divide content blocks.
- **thickness** (*float | None*) – Line thickness in points.
- **color** (*str | tuple | None*) – Theme color key or hex string.
- **style** (*str | None*) – Line style: `solid`, `dashed`, or `dotted`.
- **margin** (*float | None*) – Symmetric top/bottom margin override (applies to both).
- **margin_top** / **margin_bottom** (*float | None*) – Individual margin overrides.
- `**props` – Additional keyword arguments stored on the node.

```python
from scriber import ui

ui.separator(style="dashed", margin="lg")
```

#### Labeled Separator

`labeled_separator(text, thickness=None, color=None, style=None, gap=None, margin=None, margin_top=None, margin_bottom=None, muted=True, **props)`
- Separator with a centered label.
- **text** (*str*) – Label text.
- **thickness** (*float | None*) – Line thickness in points.
- **color** (*str | tuple | None*) – Theme color key or hex string.
- **style** (*str | None*) – Line style: `solid`, `dashed`, or `dotted`.
- **gap** (*float | None*) – Space between the label and each line segment.
- **margin** / **margin_top** / **margin_bottom** (*float | None*) – Margin controls identical to `separator`.
- **muted** (*bool*) – When `True`, label text uses the muted color variant.
- `**props` – Additional keyword arguments stored on the node.

```python
from scriber import ui

ui.labeled_separator("Overview", gap="sm")
```

#### Spacer

`spacer(size=None, **props)`
- Vertical whitespace element.
- **size** (*spacing token | float | None*) – Height of the spacer; defaults to `md`.
- `**props` – Additional keyword arguments stored on the node.

```python
from scriber import ui

ui.spacer("lg")
```

### Data & Media

#### Table

`table(data, columns=None, align=None, col_widths=None, zebra=False, header=True, compact=False, **props)`
- Tabular data renderer supporting Python lists, Pandas DataFrames, and Polars DataFrames.
- **data** (*Any*) – Source data (list of dicts/lists, Pandas DataFrame, Polars DataFrame).
- **columns** (*list | None*) – Column order/labels; defaults to keys or dataframe columns.
- **align** (*str | list | tuple | None*) – Column alignment (single token or sequence per column).
- **col_widths** (*list | tuple | None*) – Relative column widths or explicit point values.
- **zebra** (*bool*) – Enable alternating row background colors.
- **header** (*bool*) – Render a header row when column labels are present.
- **compact** (*bool*) – Reduce vertical padding for dense tables.
- **header_align** (*str | list | tuple | None*) – Optional alignment override for header cells (via `**props`).
- **header_bold** (*bool*) – Toggle bold header styling (via `**props`).
- **formats** (*dict | None*) – Numeric formatting overrides per column name or index (via `**props`).
- **currency_symbol** (*str | None*) – Custom currency symbol for formatted columns (via `**props`).
- `**props` – Additional keyword arguments forwarded to the renderer.

```python
from scriber import ui

rows = [
    {"Metric": "Revenue", "Value": "$1.2M"},
    {"Metric": "Active Users", "Value": "8,520"},
]
ui.table(rows, columns=["Metric", "Value"], zebra=True)
```

#### Figure

`figure(obj, width=None, height=None, dpi=144, align="start", caption=None, **props)`
- Embeds figure objects from Matplotlib, Seaborn, Plotnine, Plotly (via Kaleido), or Altair (via `vl-convert`).
- **obj** (*Any*) – Figure object to render.
- **width** / **height** (*float | None*) – Target dimensions in points (scale automatically when omitted).
- **dpi** (*int*) – Export resolution for rasterized figures.
- **align** (*str*) – Horizontal placement inside the column: `start`, `center`, or `end`.
- **caption** (*str | None*) – Optional caption displayed below the figure.
- `**props` – Additional keyword arguments stored on the node.

```python
from scriber import ui
import matplotlib.pyplot as plt

fig, ax = plt.subplots()
ax.plot([0, 1, 2], [0, 1, 4])
ui.figure(fig, caption="Growth trend")
```

#### Image

`image(source, width=None, height=None, fit="contain", align="start", caption=None, cache_key=None, **props)`
- Embeds images from local paths or HTTP(S) URLs.
- **source** (*str | Path | bytes*) – File path or URL.
- **width** / **height** (*spacing token | float | None*) – Target dimensions; tokens resolve to theme spacing values.
- **fit** (*str*) – Fitting mode: `contain`, `cover`, or other renderer-supported keywords.
- **align** (*str*) – Horizontal placement: `start`, `center`, or `end`.
- **caption** (*str | None*) – Optional caption rendered beneath the image.
- **cache_key** (*str | None*) – Override cache key for downloaded assets.
- `**props` – Additional keyword arguments stored on the node.

```python
from scriber import ui

ui.image("assets/logo.png", width="xl", caption="Company mark")
```

### Document Structure

#### Cover

`cover(title, subtitle=None, meta=None, align="center", page_break=True, **props)`
- Generates a dedicated cover page (inserted at the document root).
- **title** (*str*) – Main heading for the cover page.
- **subtitle** (*str | None*) – Secondary heading.
- **meta** (*dict | list | None*) – Metadata pairs or sequence of rows displayed below the title.
- **align** (*str*) – Text alignment on the page: `center`, `left`, or `right`.
- **page_break** (*bool*) – When `True`, forces the cover to occupy its own page.
- `**props` – Additional keyword arguments stored on the node.

```python
from scriber import ui

ui.cover("Quarterly Report", subtitle="Q2 2024", meta={"Prepared for": "Acme Co."})
```

#### Table of Contents

`toc(title="Table of Contents", depth=3, dot_leader=True, page_break=True, title_align="left", **props)`
- Inserts a generated table of contents based on document headings.
- **title** (*str | None*) – Heading displayed at the top of the TOC.
- **depth** (*int*) – Maximum heading depth to include (clamped between 1 and 6).
- **dot_leader** (*bool*) – When `True`, renders dot leaders between entries and page numbers.
- **page_break** (*bool*) – When `True`, TOC is placed on a dedicated page.
- **title_align** (*str*) – Alignment for the TOC title: `left`, `center`, or `right`.
- `**props` – Additional keyword arguments stored on the node.

```python
from scriber import ui

ui.toc(title="Contents", depth=2)
```
