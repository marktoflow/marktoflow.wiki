# Template Expressions

marktoflow uses **Nunjucks** (Jinja2-compatible) as its template engine with 60+ custom filters.

---

## Basic Syntax

```yaml
# Variable interpolation
message: "{{ user.name }}"

# Filters (pipeline syntax)
slug: "{{ title | lower | replace(' ', '-') }}"

# Control structures
content: |
  {% for item in items %}
  - {{ item.name }}: {{ item.value }}
  {% endfor %}
```

## Pipeline Syntax

Chain operations for clean transformations:

```yaml
# Extract owner from repo
owner: "{{ inputs.repo | split('/') | first() }}"

# Complex pipeline
result: "{{ repo | split('/') | first() | upper() | prefix('ORG: ') }}"
# "facebook/react" → "ORG: FACEBOOK"

# Multi-step processing
users: "{{ csv_data | split(',') | unique() | sort() | join(', ') }}"
```

## Regex Filters

### match — Extract with regex
```yaml
issue_key: "{{ message | match('/([A-Z]+-\\d+)/', 1) }}"
username: "{{ email | match('/^([^@]+)@/', 1) }}"
```

### notMatch — Negative match
```yaml
condition: "{{ status | notMatch('/^(error|failed)/') }}"
```

### regexReplace — Replace patterns
```yaml
cleaned: "{{ text | regexReplace('/\\d+/', '', 'g') }}"
slug: "{{ name | regexReplace('/_+/', '-', 'g') }}"
```

Pattern format: `/pattern/flags` (i = case-insensitive, g = global, m = multiline)

## String Helpers (14)

| Helper | Example | Result |
|--------|---------|--------|
| `split(delim)` | `{{ "a,b,c" \| split(",") }}` | `["a","b","c"]` |
| `join(delim)` | `{{ arr \| join("-") }}` | `"a-b"` |
| `trim()` | `{{ "  hi  " \| trim() }}` | `"hi"` |
| `upper()` | `{{ "hello" \| upper() }}` | `"HELLO"` |
| `lower()` | `{{ "HELLO" \| lower() }}` | `"hello"` |
| `title()` | `{{ "hello world" \| title() }}` | `"Hello World"` |
| `slugify()` | `{{ "Hello World!" \| slugify() }}` | `"hello-world"` |
| `prefix(str)` | `{{ "world" \| prefix("hello-") }}` | `"hello-world"` |
| `suffix(str)` | `{{ "hello" \| suffix("-world") }}` | `"hello-world"` |
| `replace(s,r)` | `{{ "a,b" \| replace(",","-") }}` | `"a-b"` |
| `truncate(n)` | `{{ "hello world" \| truncate(5) }}` | `"hello..."` |
| `substring(s,e)` | `{{ "hello" \| substring(1,4) }}` | `"ell"` |
| `contains(s)` | `{{ "hello" \| contains("ell") }}` | `true` |
| `capitalize()` | `{{ "hello" \| capitalize() }}` | `"Hello"` |

## Array Helpers (10)

| Helper | Example | Result |
|--------|---------|--------|
| `first()` | `{{ [1,2,3] \| first() }}` | `1` |
| `last()` | `{{ [1,2,3] \| last() }}` | `3` |
| `nth(i)` | `{{ [1,2,3] \| nth(1) }}` | `2` |
| `count()` | `{{ [1,2,3] \| count() }}` | `3` |
| `sum()` | `{{ [1,2,3] \| sum() }}` | `6` |
| `unique()` | `{{ [1,2,2,3] \| unique() }}` | `[1,2,3]` |
| `flatten()` | `{{ [[1],[2]] \| flatten() }}` | `[1,2]` |
| `reverse()` | `{{ [1,2,3] \| reverse() }}` | `[3,2,1]` |
| `sort()` | `{{ [3,1,2] \| sort() }}` | `[1,2,3]` |
| `slice(s,e)` | `{{ [1,2,3,4] \| slice(1,3) }}` | `[2,3]` |

## Object Helpers (7)

| Helper | Description |
|--------|-------------|
| `path(str)` | Access nested path: `{{ user \| path("contact.email") }}` |
| `keys()` | Get object keys |
| `values()` | Get object values |
| `entries()` | Get key-value pairs |
| `pick(...keys)` | Select specific keys |
| `omit(...keys)` | Exclude specific keys |
| `merge(other)` | Merge two objects |

## Date Helpers (5)

| Helper | Description |
|--------|-------------|
| `now()` | Current timestamp |
| `format_date(fmt)` | Format: `{{ date \| format_date("YYYY-MM-DD") }}` |
| `add_days(n)` | Add days to date |
| `subtract_days(n)` | Subtract days |
| `diff_days(other)` | Days between two dates |

Format patterns: `YYYY`, `MM`, `DD`, `HH`, `mm`, `ss`

## Logic Helpers (5)

| Helper | Description |
|--------|-------------|
| `default(val)` | Fallback value: `{{ x \| default("N/A") }}` |
| `or(...vals)` | First truthy value |
| `and(...vals)` | Check all truthy |
| `not()` | Negate boolean |
| `ternary(t,f)` | Conditional: `{{ ok \| ternary("yes","no") }}` |

## Validation Helpers (6)

`is_array()`, `is_object()`, `is_string()`, `is_number()`, `is_empty()`, `is_null()`

## JSON Helpers (2)

| Helper | Description |
|--------|-------------|
| `parse_json()` | Parse JSON string to object |
| `to_json()` | Stringify object to JSON |

## Math Helpers (6)

`abs()`, `round()`, `floor()`, `ceil()`, `min()`, `max()`

## Built-in Operations

### core.set — Set variables
```yaml
- action: core.set
  inputs:
    count: 42
    message: "Hello"
```

### core.transform — Array transformations
```yaml
# Map
- action: core.transform
  inputs:
    input: "{{ issues }}"
    operation: map
    expression: "{{ item.key }}"
  output_variable: keys

# Filter
- action: core.transform
  inputs:
    input: "{{ issues }}"
    operation: filter
    expression: "{{ item.status == 'open' }}"
  output_variable: open_issues
```

Operations: `map`, `filter`, `reduce`, `find`, `group_by`, `unique`, `sort`

### core.extract — Safe nested access
```yaml
- action: core.extract
  inputs:
    input: "{{ api_response }}"
    path: "data.user.email"
    default: "unknown@example.com"
  output_variable: email
```

### core.format — Value formatting
```yaml
- action: core.format
  inputs:
    value: "{{ timestamp }}"
    type: date           # date, number, currency, string, json
    format: "YYYY-MM-DD"
  output_variable: formatted
```
