# Multi selection
A multi selection lets the user choose none, one or several options from a list of predefined options. It is shown to the user as a group of checkboxes. See [Radiobuttons](appspec/current/settings/radiobuttons.md) if exactly one option must be chosen.

## Example
```json
{
  "id": "testMultiSelection",
  "name": "Test Multi Selection",
  "description": "Select none, one or several options.",
  "defaultValue": ["some-value"],
  "type": "MULTI_SELECTION",
  "options": [{
      "value": "some-value",
      "displayText": "Some Value"
    },
    {
      "value": "another-value",
      "displayText": "Another Value"
    },
    {
      "value": "third-value",
      "displayText": "Third Value"
    }]
}
```

!\> The `defaultValue` is a list. Each of its elements must be available as an option. An empty list `[]` (nothing selected) is allowed.

!\> If the `defaultValue` argument is removed, nothing is selected by default, i.e. the default is `[]`.

!\> `null` is neither a valid `defaultValue` nor a valid option `value`. An empty selection is expressed by `[]`.

## Using the value in your App
The App receives a list of the selected option values, in the order of the `options`.

In Python, the value is always a `list`, e.g. `["some-value", "third-value"]` or `[]`.

In R, the JSON list is converted by `jsonlite`, which changes its type depending on the number of selected values:

| Selection | Value in R |
|---|---|
| `["some-value", "third-value"]` | `chr [1:2] "some-value" "third-value"` |
| `["some-value"]` | `chr "some-value"` |
| `[]` | `list()` |

Therefore, use `%in%`, `length()` or a loop to work with the value. Do not check with `is.character()`, because an empty selection arrives as `list()`.

```r
if ("third-value" %in% testMultiSelection) {
  # option "third-value" is selected
}
if (length(testMultiSelection) == 0) {
  # nothing is selected
}
```
