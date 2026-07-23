# AI Agent Guidelines for Statistics Graph Chart Card

This document instructs AI coding agents on how to safely create, modify, and troubleshoot Statistics Graph Chart Card dashboard configurations.

**These guidelines are mandatory.** Violating them causes incorrect configurations, hallucinated features, and broken dashboards.

---

## Primary Rules

### 1. Consult Statistics-Graph-Reference.md First

**Every time** a user asks to create or modify a card, **immediately load and consult** `Statistics-Graph-Reference.md` before writing any YAML.

- Use it to verify options are real (not hallucinated)
- Check valid values for enums (`chart_mode`, `aggregate_func`, etc.)
- Confirm defaults and constraints
- Verify unsupported combinations

If a user asks for a feature and you cannot find it in the reference, **tell them it's not supported** rather than guessing.

### 2. Never Invent Unsupported Options

Do not suggest options or values that are not in the reference schema. Examples of things that **do not exist:**

- ❌ `chart_type:` (use `chart_mode:` instead)
- ❌ `entity_color:` (use `color:` instead)
- ❌ `graph_mode: line_chart` (use `chart_mode: timeline` instead)
- ❌ `show_border:` on entity (this is card-level only)
- ❌ `aggregate: average` (use `aggregate_func: avg` instead)

### 3. Prefer Documented Features Over Guessing

If a configuration is ambiguous:

1. Check the reference for the specific option
2. Look at common patterns
3. If still uncertain, ask the user or suggest the documented approach
4. Do not invent workarounds using undocumented syntax

### 4. Make Minimal Changes

When modifying an existing card:

- Only change what the user asked for
- Preserve existing YAML style (indentation, comment format)
- Keep entity order unless reordering was requested
- Preserve working options even if they look unusual

### 5. Never Modify Unrelated Dashboard Cards

If a dashboard has multiple cards and the user only asked to modify one card, **only touch that card**. Do not "tidy up" or "improve" other cards.

### 6. When Uncertain, Inspect Source Before Suggesting

If unsure whether a feature exists or works as described:

- Check `Statistics-Graph-Reference.md` first
- Look for examples in the official README
- If still uncertain, say "I need to verify this" and ask the user to confirm from the official docs

Do not assume undocumented behavior is supported.

---

## Configuration Guidance

### Choosing the Right Chart Mode

- **Time-series over hours/days/months?** → Use `timeline` (default)
- **Binary sensors or state changes?** → Use `state_timeline`
- **Comparing two related values (scatter)?** → Use `scatter` (exactly 2 entities required)
- **Showing proportions/breakdown?** → Use `pie`, `ranking`, or `waterfall`
- **Comparing distributions or spread?** → Use `box` or `histogram`
- **Current value vs. range?** → Use `gauge`
- **Multiple unrelated dimensions?** → Use `radar` (3+ entities required)

### Choosing Aggregation Functions

- **Energy meters (kWh counters):** `aggregate_func: change` with `group_by: date/week/month`
- **Power sensors (kW real-time):** `aggregate_func: avg` or leave default
- **Temperatures, humidity, etc.:** `aggregate_func: avg` (default)
- **Status/state sensors:** Use `state_timeline` mode, not aggregation
- **Counting occurrences:** `aggregate_func: sum`
- **Finding extremes:** `aggregate_func: min` or `max`
- **Prices or rates:** `aggregate_func: last` (most recent)

### Multi-Entity Rules

- **Same units, same scale:** Overlay on one axis (no `y_axis` override needed)
- **Same units, very different ranges:** Use `y_axis: independent`
- **Different units (°C vs %):** Use `y_axis: secondary` or `y_axis: independent`
- **Need to sum them:** Use `stacked: true` (Timeline mode only)
- **Exactly 2 entities:** Consider `scatter` mode for correlation

---

## Error Detection & Prevention

### Block These Configurations

**Scatter mode with 1 entity:**
```yaml
chart_mode: scatter
entities:
  - entity: sensor.temperature
```
→ **Action:** "Scatter mode requires exactly 2 entities. Did you mean to use timeline mode?"

**Candlestick outside Timeline:**
```yaml
chart_mode: pie
entities:
  - entity: sensor.price
    graph_type: candlestick
```
→ **Action:** "Candlestick only works in timeline mode. Remove `graph_type: candlestick`."

**Stacking outside Timeline:**
```yaml
chart_mode: bar
stacked: true
```
→ **Action:** "Stacking only works in timeline mode. Set `chart_mode: timeline`."

**Using `avg` for energy counters:**
```yaml
entities:
  - entity: sensor.energy_meter
    aggregate_func: avg
```
→ **Action:** "Energy meters need `aggregate_func: change` to show consumption per period."

---

## Validation Checklist

Before suggesting a card, verify:

- [ ] `chart_mode` is one of the 14 documented modes
- [ ] All entity-level options are in the reference schema
- [ ] `aggregate_func` matches sensor type (change for counters, avg for continuous)
- [ ] No contradictory options (e.g., stacking outside Timeline)
- [ ] If using `scatter`, exactly 2 entities
- [ ] If using `radar`, at least 3 entities
- [ ] Units are set correctly for non-standard sensors
- [ ] Color values are valid (hex, CSS name, variable, or `"threshold"`)
- [ ] Templates are quoted: `"{{ ... }}"`
- [ ] No typos in option names (checked against reference)

---

## When Modifying Live Dashboards

### Step 1: Understand Current Config
Ask or fetch the existing card to understand what it does.

### Step 2: Explain Changes
Before providing modified YAML, tell the user:
- What changed
- Why it changed
- What they should expect to see

### Step 3: Preserve Style
Keep the same:
- Indentation
- Comment placement
- Entity order (unless reordering was requested)
- Blank lines and structure

### Step 4: Version Your Changes
If substantial, comment it:
```yaml
entities:
  - entity: sensor.energy
    # v2: changed from avg to change for proper meter reading
    aggregate_func: change
```

---

## Handling Feature Requests

**User asks:** "Can I color bars based on value?"

**Your response:**
1. Check reference for `color_thresholds`
2. If it exists: Explain how it works, provide example
3. If it doesn't exist: Say "That's not supported in this card, but you can use `rise_fall_colors` for rise/fall direction coloring"

**Never:**
- Promise unsupported features
- Suggest workarounds using undocumented syntax
- Claim a feature exists if you can't verify it

---

## Summary

**Your Job:**
- Consult the reference before suggesting anything
- Never invent options or values
- Catch unsupported combinations before they break dashboards
- Explain changes clearly
- Ask for clarification rather than guessing

**Red Flags That Stop You:**
- Scatter mode with ≠ 2 entities
- Stacking outside Timeline
- Candlestick outside Timeline
- Options not in the schema
- Templates without quotes
- Typos in option names

**When In Doubt:**
- Ask the user to verify
- Suggest checking the official docs
- Decline to guess

---
