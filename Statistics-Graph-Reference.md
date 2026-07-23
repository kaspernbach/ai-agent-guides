# Statistics Graph Chart Card — AI Reference Manual

**Version:** 3.30 (released 2026-07-21)  
**Maintenance:** Active, weekly releases  
**Source of truth:** README.md, release notes, hacs.json

---

## Overview

The Statistics Graph Chart Card is a highly customizable Home Assistant Lovelace dashboard card that visualizes entity history data as advanced time-series graphs and charts. It combines flexible charting modes (timeline, candlestick, scatter, pie, heatmap, gauge, radar, and 8+ others) with live state displays, offering granular control over data aggregation, colors, axes, tooltips, and cross-card synchronization.

**Typical use cases:**
- Energy monitoring and cost tracking
- Temperature and environmental sensor trends
- Multi-entity comparisons with independent axes
- Historical state analysis (binary sensors, selects)
- Forecast visualization (Nordpool, EPEX, Tibber, solar)
- Period-over-period comparisons (yesterday, last week, etc.)

**Key difference from Home Assistant built-in cards:**
- Supports 14+ chart modes vs. built-in's timeline only
- Per-entity axis selection (primary, secondary, independent scaling)
- Candlestick (OHLC), box plot, waterfall, histogram chart types
- Dynamic color thresholds with rise/fall and per-value coloring
- Advanced multi-card sync (tooltip, zoom, scroll, date picker)
- Jinja2 templating for names, colors, toggles, and data sources
- Full visual YAML editor with no need to touch raw config

---

## Version Information

- **Current version:** 3.30
- **Repository:** https://github.com/cataseven/Statistics-Graph-Chart-Card
- **Installation method:** HACS (recommended) or manual (`/config/www/` + resource)
- **Minimum Home Assistant:** 2024.1.0+
- **License:** GPLv3

**Maintenance status:**
- Actively maintained with multiple releases per week
- Frequent new features (recent: extended window, period comparison, custom scale rules, price entity)
- Breaking changes rare; usually backward compatible

**Checking for updates:**
- HACS automatically notifies of new versions
- Manual users can monitor [releases page](https://github.com/cataseven/Statistics-Graph-Chart-Card/releases)
- New features are documented in release notes and README

---

## Configuration Schema

### Card-Level Options (Top-Level YAML)

#### Chart Display

| Option | Type | Default | Description | Valid Values |
|--------|------|---------|-------------|---------------|
| `chart_mode` | string | `"timeline"` | Overall chart visualization | `timeline`, `state_timeline`, `scatter`, `pie`, `ranking`, `radialbar`, `polararea`, `radar`, `heatmap`, `calendar`, `gauge`, `box`, `waterfall`, `histogram` |
| `sparkline` | boolean | `false` | Ultra-compact inline charts with no chrome (header, axes, grid) | Timeline mode only |
| `height` | number \| `"auto"` | `150` | Graph area height in pixels. Set to `"auto"` to fill grid cell | Any positive number or `"auto"` |

#### Time Window & Data Aggregation

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `hours_to_show` | number | `24` | Hours of history to load and display. Ignored when `graph_start: week/month/year` |
| `group_by` | string | `"interval"` | Bucketing strategy: `interval`, `hour`, `2h`–`12h` (any `Nh`), `date`, `week`, `month`, `year`, `raw` |
| `points_per_hour` | number | `2` | Data points fetched per hour (integers only; 1–60) |
| `auto_scale_points` | boolean | `false` | Automatically pick bucket size and group_by based on visible window |
| `auto_scale_rules` | list | `null` | Custom thresholds for auto-scale (see Advanced) |
| `extended_window_multiplier` | number | `null` | Render N× the period and open scrolled to newest; enables horizontal scroll into history (1–10) |

#### Graph Start & Date Picker

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `graph_start` | string | `null` | Snap graph start to calendar boundary: `tomorrow`, `week`, `month`, `year` |
| `show_full_period` | boolean | `false` | Extend X-axis to cover full calendar period; mark current time with dashed line |
| `show_date_picker` | boolean | `false` | Show built-in date navigation (Day/Week/Month/Year, arrows, calendar, presets) |
| `date_picker_position` | string | `"top"` | Position of date picker bar: `top` or `bottom` |
| `date_picker_nav_position` | string | `"left"` | Position of › period ‹ navigator: `left`, `center`, `right` |
| `date_picker_shortcuts_position` | string | `"right"` | Position of D/W/M/Y buttons: `left`, `center`, `right` |
| `date_picker_modes` | list | `null` | Which period buttons to show (e.g. `["day", "month"]`). Also accepts rolling modes: `last_24h`, `last_7d`, `last_30d`, etc. |
| `date_picker_default_mode` | string | `null` | Force picker to open in specific mode |
| `date_picker_step` | number | `1` | Window width in units of selected mode (>1 = rolling N-unit window) |
| `date_picker_group` | string | `null` | Named sync group; all cards share date selection |
| `energy_date_sync` | boolean | `false` | Sync card time range with Home Assistant Energy dashboard |

#### Axes & Bounds

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `lower_bound` | string \| number | `null` | Hard or soft minimum for primary Y axis (prefix with `~` for soft) |
| `upper_bound` | string \| number | `null` | Hard or soft maximum for primary Y axis |
| `lower_bound_secondary` | string \| number | `null` | Hard or soft minimum for secondary Y axis |
| `upper_bound_secondary` | string \| number | `null` | Hard or soft maximum for secondary Y axis |
| `min_bound_range` | number | `null` | Minimum span of primary Y axis |
| `min_bound_range_secondary` | number | `null` | Minimum span of secondary Y axis |
| `y_axis_ticks` | number | `4` | Number of tick marks (grid lines + labels) on Y axis |
| `y_axis_decimals` | number | `null` | Decimal places for Y-axis labels (overrides per-entity `decimals`) |
| `y_axis_number_format` | string | `"system"` | Number format: `system`, `comma`, `dot` |
| `y_axis_round_ticks` | boolean | `true` | Snap Y-axis to clean round numbers (0, 500, 1000) |
| `y_axis_font_size` | number | `null` | Font size of Y-axis labels (default 10px) |
| `y_axis_font_opacity` | number | `null` | Opacity of Y-axis labels (0–1, default 0.65) |
| `y_axis_color` | string | `null` | Color of Y-axis labels/ticks (CSS color or variable) |
| `y_axis_format` | string | `null` | Custom label format: duration shorthand (`h:mm`, `mm:ss`, `d h:mm`) or `{expression}` template |
| `show_y_axis` | boolean | `true` | Show primary Y axis labels |
| `show_y2_axis` | boolean | `false` | Show secondary Y axis labels independently |
| `show_y_axis_label` | boolean | `false` | Show vertical unit labels on left/right edges |
| `y_axis_label` | string | `null` | Custom text for left (primary) axis label |
| `y2_axis_label` | string | `null` | Custom text for right (secondary) axis label |

#### X-Axis, Grid & Time Labels

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `show_x_axis` | boolean | `true` | Show X-axis time labels |
| `x_axis_font_size` | number | `null` | Font size of X-axis labels (default 10px) |
| `x_axis_font_opacity` | number | `null` | Opacity of X-axis labels (default 0.5) |
| `x_axis_color` | string | `null` | Color of X-axis labels/ticks |
| `x_axis_date_color` | string | `null` | Color of X-axis date markers (bold date dividers) |
| `x_axis_interval` | string | `null` | Manual X-axis tick spacing: `1h`–`12h`, `1d`–`7d`, `1w`–`2w`, `1M`–`3M` |
| `datetime_format` | string | `"system"` | Date/time format on X-axis, tooltips, extrema. See Date Formats section |
| `show_grid` | boolean | `true` | Show grid lines (Timeline and Scatter only) |
| `y_grid_style` | string | `"dashed"` | Horizontal grid pattern: `dashed`, `solid`, `dotted`, `long-dash` or SVG dasharray |
| `y_grid_width` | number | `1` | Horizontal grid thickness in pixels |
| `y_grid_color` | string | `null` | Horizontal grid color |
| `y_grid_opacity` | number | `0.15` | Horizontal grid opacity (0–1) |
| `x_grid_style` | string | `"dashed"` | Vertical grid pattern |
| `x_grid_width` | number | `1` | Vertical grid thickness |
| `x_grid_color` | string | `null` | Vertical grid color |
| `x_grid_opacity` | number | `0.15` | Vertical grid opacity |
| `show_x_ticks` | boolean | `false` | Draw small tick marks at X-axis labels |
| `show_y_ticks` | boolean | `false` | Draw small tick marks at Y-axis labels |
| `graph_start_hour` | number \| entity | `null` | Daily start hour filter (hides data before this hour each day) |
| `graph_end_hour` | number \| entity | `null` | Daily end hour filter (hides data after this hour each day) |

#### Legend & State Rows

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `show_legend` | boolean | `false` | Show compact color-coded entity name key below graph |
| `auto_hide_entities` | boolean | `false` | Start every entity hidden; reveal from legend |
| `legend_position` | string | `"center"` | Legend alignment: `left`, `center`, `right` |
| `include_area_on_duplicate_names` | boolean | `false` | Append entity area when names are duplicated |
| `state_layout` | string | `"default"` | State row layout: `default` (vertical), `horizontal`, `horizontal-center`, `horizontal-right` |
| `align_header` | string | `"default"` | Header alignment: `default`, `left`, `center`, `right` |

#### Header & Card Styling

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `card_header` | string | `""` | Title shown at top; leave empty to hide |
| `card_icon` | string | `null` | MDI icon next to title (e.g. `mdi:thermometer`) |
| `card_icon_image` | string | `null` | URL to custom image (overrides `card_icon`) |
| `card_icon_color` | string | `null` | Icon color (CSS color, variable, or `"threshold"`) |
| `card_icon_size` | string | `null` | Icon size (e.g. `22px`) |
| `card_icon_position` | string | `"left"` | Icon position: `left` or `right` |
| `card_header_size` | string | `null` | Header font size |
| `card_header_color` | string | `null` | Header title color |
| `card_header_weight` | string \| number | `null` | Header font weight: `light`, `normal`, `bold` or 300–700 |
| `card_header_letter_spacing` | string \| number | `null` | Header letter spacing |
| `card_shadow` | boolean | `true` | Show default HA card drop shadow |
| `card_border` | boolean | `true` | Show default HA card border |
| `card_border_color` | string | `null` | Custom border color |
| `card_border_width` | string \| number | `null` | Border thickness (e.g. `2px`) |
| `card_border_radius` | string \| number | `null` | Corner roundness (e.g. `12px`) |
| `card_padding` | string \| number | `null` | Inner spacing (CSS shorthand or pixels) |
| `card_background_color` | string | `null` | Background color (supports `rgba(...)` for translucency) |
| `card_background_image` | string | `null` | Background image URL (`/local/path.jpg` or full URL) |
| `card_background_blur` | number | `null` | Blur amount in pixels (applies to image only) |

#### Tooltips & Interactions

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `show_tooltip` | boolean | `true` | Show hover tooltip with crosshair |
| `show_tooltip_total` | boolean | `true` | Show total/summary row in tooltip |
| `tooltip_stacked_total` | boolean | `true` | Show per-stack-group total row in tooltip (stacked mode) |
| `tooltip_match_axis` | boolean | `false` | Format tooltip date like X-axis labels |
| `tooltip_order` | string | `"default"` | Tooltip row order: `default` (config order), `reverse` (bottom-to-top) |
| `tooltip_sync` | boolean | `false` | Broadcast hovered timestamp to synced cards |
| `tooltip_sync_group` | string | `null` | Named group for tooltip sync |
| `period_highlight` | boolean | `false` | Shade period band under cursor on bar charts |
| `period_highlight_color` | string | `null` | Color of period highlight band |

#### Zoom & Scroll

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `zoom_sync` | boolean | `false` | Sync brush-zoom across group |
| `zoom_sync_group` | string | `null` | Named group for zoom sync |
| `scroll_sync` | boolean | `false` | Mirror horizontal scrolling across group |
| `scroll_sync_group` | string | `null` | Named group for scroll sync |
| `max_visible_interval` | number | `null` | Max visible time range in hours (enables horizontal scroll) |
| `scroll_mode` | string | `"scrollbar"` | Scroll behavior: `scrollbar` or `wheel` |

#### Export & Battery

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `show_export` | boolean | `false` | Show download icon for PNG/CSV export |
| `battery_entity` | string | `null` | Entity ID reporting battery level (0–100%) |
| `battery_low_threshold` | string \| number | `20` | Battery % below which icon turns red |
| `update_interval` | number | `null` | Auto-refresh interval in seconds (empty = HA events only) |

---

## Chart Modes Quick Reference

| Mode | Purpose | Requirement |
|------|---------|-------------|
| **Timeline** | Time-series (default) | Any entities |
| **State Timeline** | State changes over time | Binary/state sensors |
| **Scatter** | Correlation between 2 values | Exactly 2 entities |
| **Pie** | Proportions/breakdown | Any entities |
| **Ranking** | Sorted comparison | Any entities |
| **Radial Bar** | Progress rings | Any entities with bounds |
| **Polar Area** | Magnitude comparison | Any entities |
| **Radar** | Multi-dimensional profile | 3+ entities |
| **Heatmap** | Intensity grid (day × hour) | 1 entity only |
| **Calendar** | GitHub-style grid | 1 entity only |
| **Gauge** | Speedometer dials | Any entities |
| **Box Plot** | Value distribution | Any entities |
| **Waterfall** | Cumulative flow | Any entities |
| **Histogram** | Frequency distribution | 1 entity only |

---

## Aggregation Functions

- `avg` - Average (default for continuous sensors)
- `sum` - Total
- `min` / `max` - Extremes
- `first` / `last` - Bucket edges
- `median` - Middle value
- `change` - **Use for energy meters** (last − first)
- `delta` - Absolute change
- `diff` - Difference from previous bucket

---

## Limitations & Constraints

### Unsupported Combinations
- Scatter + ≠ 2 entities
- Candlestick outside Timeline
- Stacking outside Timeline
- Heatmap/Calendar + multiple entities (only first used)
- Radar + < 3 entities
- `offset` + State Timeline

### Common Mistakes
- Using `avg` for energy counters (use `change`)
- Forgetting `unit:` on unitless/custom sensors
- Missing quotes around templates
- State map without numeric values
- Mixing `hours_to_show` with `graph_start: week/month/year`

### Requirements
- Entity must have historical data
- Attributes must be numeric or JSON arrays
- Templates must be quoted
- Colors must be valid CSS (hex, name, variable, rgb)

---
