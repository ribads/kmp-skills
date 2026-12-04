# Schema v8 JSON Examples

Every example below conforms to Synapse Schema **v8** (`uiScreenJsonSchema()` and `UIScreen.validate()`).

---

## Basic Layout (Compact Dimensions, Unified `Button`, `Card` Column Default)

```json
{
  "type": "Column",
  "spacing": 12,
  "modifier": { "fillMaxWidth": true, "padding": 16 },
  "children": [
    {
      "type": "Card",
      "spacing": 4,
      "modifier": { "padding": 16 },
      "children": [
        { "type": "Icon", "icon": "check", "size": 20, "intent": "Success", "container": "Circle" },
        { "type": "Text", "content": "Transfer complete", "style": "HeadingM", "textFormat": { "intent": "Success" } },
        { "type": "MoneyText", "amount": 249999, "currency": "GBP", "style": "H1" }
      ]
    },
    { "type": "Spacer", "modifier": { "height": 12 } },
    { "type": "Button", "title": "Done", "variant": "Primary", "actionId": "dismiss" }
  ]
}
```

---

## Full v8 App: `$components`, `$styles`, `$options`, `DataExpr`, `Lookup`, `Tray.bind`, `confirm`, `args`/`param`, `DataEffect.If`, `ShowToast`

```json
{
  "requires": { "minSchemaVersion": 8 },
  "startPage": "tasks",
  "theme": { "brand": "#1B2A4A", "neutral": "Warm", "corners": "Soft" },
  "$styles": {
    "page": { "fillMaxWidth": true, "paddingHorizontal": 16, "paddingVertical": 12 },
    "card": { "padding": 16 }
  },
  "$options": {
    "priorities": [
      { "key": "low", "label": "Low" },
      { "key": "normal", "label": "Normal" },
      { "key": "high", "label": "High" }
    ],
    "tags": [
      { "key": "work", "label": "Work" },
      { "key": "personal", "label": "Personal" },
      { "key": "urgent", "label": "Urgent" }
    ]
  },
  "$components": {
    "KpiTile": {
      "params": { "highlight": false },
      "root": {
        "type": "Card",
        "spacing": 4,
        "modifier": { "styleRef": "card", "weight": 1 },
        "children": [
          { "type": "Text", "content": "{{$props.label}}", "style": "LabelS" },
          {
            "type": "Text",
            "content": "{{$props.value}}",
            "style": "H2",
            "textFormat": { "intent": "Emphasis" },
            "conditionalFormats": [
              { "when": "{{$props.highlight}}", "format": { "intent": "Warning", "bold": true } }
            ]
          },
          { "type": "Slot" }
        ]
      }
    }
  },
  "data": {
    "fields": {
      "search": { "type": "string", "default": "", "persist": false },
      "show_completed": { "type": "boolean", "default": false, "persist": false },
      "sheet_open": { "type": "boolean", "default": false, "persist": false },
      "draft_title": { "type": "string", "default": "", "persist": false },
      "draft_priority": { "type": "string", "default": "normal", "persist": false },
      "draft_category": { "type": "string", "default": "eng", "persist": false },
      "draft_tags": { "type": "stringList", "default": [], "persist": false },
      "open_count": {
        "type": "long",
        "computed": {
          "type": "count",
          "collection": "tasks",
          "where": { "type": "eq", "left": { "type": "item", "path": "done" }, "right": false }
        }
      },
      "urgent_count": {
        "type": "long",
        "computed": {
          "type": "count",
          "collection": "tasks",
          "where": {
            "type": "and",
            "operands": [
              { "type": "eq", "left": { "type": "item", "path": "done" }, "right": false },
              { "type": "contains", "text": { "type": "item", "path": "tags" }, "needle": "urgent" }
            ]
          }
        }
      }
    },
    "collections": {
      "categories": {
        "schema": { "id": "string", "name": "string" },
        "initialData": [
          { "id": "eng", "name": "Engineering" },
          { "id": "ops", "name": "Operations" }
        ]
      },
      "tasks": {
        "schema": {
          "id": "long",
          "title": "string",
          "priority": "string",
          "category_id": "string",
          "tags": "stringList",
          "done": "boolean",
          "created_at": "long"
        },
        "orderBy": [
          { "field": "done", "direction": "asc" },
          { "field": "created_at", "direction": "desc" }
        ],
        "computed": {
          "category_name": {
            "type": "lookup",
            "collection": "categories",
            "field": "name",
            "match": { "column": "id", "on": "category_id" }
          }
        },
        "initialData": [
          { "id": 1, "title": "Publish schema v8 docs", "priority": "high", "category_id": "eng", "tags": ["work", "urgent"], "done": false, "created_at": 1730000000000 }
        ]
      }
    },
    "mutations": {
      "open_sheet": {
        "type": "trigger",
        "then": [{ "type": "setField", "field": "sheet_open", "value": true }]
      },
      "add_task": {
        "type": "insert",
        "collection": "tasks",
        "record": {
          "title": { "type": "field", "name": "draft_title" },
          "priority": { "type": "field", "name": "draft_priority" },
          "category_id": { "type": "field", "name": "draft_category" },
          "tags": { "type": "field", "name": "draft_tags" },
          "done": false,
          "created_at": { "type": "now" }
        },
        "then": [
          { "type": "clearFields", "fields": ["draft_title", "draft_priority", "draft_tags"] },
          { "type": "setField", "field": "sheet_open", "value": false },
          {
            "type": "if",
            "condition": { "type": "notEmpty", "value": { "type": "insertedId" } },
            "then": [{ "type": "showToast", "message": "Task added", "intent": "Success" }]
          }
        ]
      },
      "set_priority": {
        "type": "update",
        "collection": "tasks",
        "id": { "type": "item", "path": "id" },
        "values": { "priority": { "type": "param", "name": "priority" } },
        "then": [{ "type": "showToast", "message": "Priority updated" }]
      },
      "clear_completed": {
        "type": "deleteWhere",
        "collection": "tasks",
        "where": { "type": "eq", "left": { "type": "item", "path": "done" }, "right": true },
        "confirm": {
          "title": "Clear completed tasks?",
          "message": "Completed items will be removed permanently.",
          "confirmLabel": "Clear",
          "destructive": true
        },
        "then": [{ "type": "showToast", "message": "Completed tasks cleared", "intent": "Success" }]
      }
    }
  },
  "pages": [
    {
      "id": "tasks",
      "root": {
        "type": "Scaffold",
        "topBar": {
          "type": "TopNavBar",
          "title": "Tasks ({{open_count}})",
          "trailingActions": [
            { "icon": "delete", "label": "Clear completed", "actionId": "mutation:clear_completed" }
          ]
        },
        "fab": {
          "type": "Button",
          "title": "New task",
          "icon": "add",
          "actionId": "mutation:open_sheet"
        },
        "children": [
          {
            "type": "Column",
            "spacing": 12,
            "modifier": { "styleRef": "page", "fillMaxHeight": true },
            "children": [
              {
                "type": "Row",
                "spacing": 8,
                "children": [
                  { "type": "Use", "component": "KpiTile", "props": { "label": "Open", "value": "{{open_count}}" } },
                  {
                    "type": "Use",
                    "component": "KpiTile",
                    "props": {
                      "label": "Urgent",
                      "value": "{{urgent_count}}",
                      "highlight": { "type": "gt", "left": { "type": "field", "name": "urgent_count" }, "right": 0 }
                    },
                    "children": [
                      { "type": "Text", "content": "Needs attention", "style": "BodyXs", "when": { "type": "gt", "left": { "type": "field", "name": "urgent_count" }, "right": 0 } }
                    ]
                  }
                ]
              },
              { "type": "SearchBar", "placeholder": "Search tasks...", "bind": "search" },
              { "type": "Switch", "label": "Show completed", "bind": "show_completed" },
              {
                "type": "LazyColumn",
                "spacing": 8,
                "modifier": { "weight": 1 },
                "dataSource": "tasks",
                "searchKey": "search",
                "searchFields": ["title", "category_name"],
                "filter": {
                  "type": "or",
                  "operands": [
                    { "type": "field", "name": "show_completed" },
                    { "type": "eq", "left": { "type": "item", "path": "done" }, "right": false }
                  ]
                },
                "itemTemplate": {
                  "type": "Card",
                  "spacing": 6,
                  "modifier": { "styleRef": "card" },
                  "children": [
                    {
                      "type": "ListItem",
                      "overline": "{{item.category_name | default:General}}",
                      "title": "{{item.title}}",
                      "subtitle": "Tags: {{item.tags | default:None}}",
                      "check": "item.done"
                    },
                    {
                      "type": "Row",
                      "horizontalArrangement": "SpaceBetween",
                      "verticalAlignment": "Center",
                      "children": [
                        {
                          "type": "Text",
                          "content": "{{item.priority | uppercase}}",
                          "style": "LabelS",
                          "conditionalFormats": [
                            { "when": { "type": "eq", "left": { "type": "item", "path": "priority" }, "right": "high" }, "format": { "intent": "Error", "bold": true } },
                            { "when": { "type": "eq", "left": { "type": "item", "path": "priority" }, "right": "normal" }, "format": { "intent": "Warning" } }
                          ]
                        },
                        {
                          "type": "Button",
                          "title": "Mark High",
                          "variant": "Ghost",
                          "size": "Small",
                          "when": { "type": "neq", "left": { "type": "item", "path": "priority" }, "right": "high" },
                          "actionId": "mutation:set_priority",
                          "actionArgs": { "priority": "high" }
                        }
                      ]
                    }
                  ]
                }
              },
              {
                "type": "EmptyState",
                "when": { "type": "eq", "left": { "type": "count", "collection": "tasks" }, "right": 0 },
                "icon": "checklist",
                "title": "No tasks yet",
                "subtitle": "Tap New task to get started"
              },
              {
                "type": "Tray",
                "bind": "sheet_open",
                "stickyBottom": {
                  "type": "Button",
                  "title": "Save task",
                  "actionId": "mutation:add_task",
                  "enabledWhen": { "type": "notEmpty", "value": { "type": "field", "name": "draft_title" } },
                  "modifier": { "fillMaxWidth": true, "padding": 16 }
                },
                "children": [
                  { "type": "Text", "content": "New task", "style": "HeadingM" },
                  { "type": "TextField", "label": "Title", "placeholder": "What needs doing?", "bind": "draft_title" },
                  { "type": "DropdownField", "label": "Priority", "optionsRef": "priorities", "bind": "draft_priority" },
                  { "type": "ChipGroup", "optionsRef": "tags", "multiSelect": true, "bind": "draft_tags" }
                ]
              }
            ]
          }
        ]
      }
    }
  ]
}
```

---

## Operations: `OnAppear`, `Skeleton` Loading, `Button.enabledWhen`/`loadingWhen`, Failure Handling

```json
{
  "requires": { "minSchemaVersion": 8 },
  "startPage": "orders",
  "data": {
    "fields": {
      "loading_orders": { "type": "boolean", "default": false, "persist": false },
      "new_title": { "type": "string", "default": "", "persist": false },
      "saving": { "type": "boolean", "default": false, "persist": false },
      "save_error": { "type": "string", "default": "", "persist": false }
    },
    "collections": {
      "orders": { "schema": { "id": "string", "title": "string" } }
    },
    "operations": {
      "list_orders": {
        "pendingField": "loading_orders",
        "result": { "type": "replaceCollection", "collection": "orders" }
      },
      "create_order": {
        "input": { "title": { "type": "field", "name": "new_title" } },
        "pendingField": "saving",
        "failureField": "save_error",
        "result": { "type": "replaceCollection", "collection": "orders" },
        "onSuccess": [
          { "type": "clearFields", "fields": ["new_title"] },
          { "type": "showToast", "message": "Order created", "intent": "Success" },
          { "type": "back" }
        ]
      }
    }
  },
  "pages": [
    {
      "id": "orders",
      "root": {
        "type": "Column",
        "spacing": 12,
        "modifier": { "padding": 16, "fillMaxHeight": true },
        "children": [
          { "type": "OnAppear", "actionIds": ["operation:list_orders"] },
          {
            "type": "Column",
            "spacing": 8,
            "when": { "type": "field", "name": "loading_orders" },
            "children": [
              { "type": "Skeleton", "modifier": { "height": 56 } },
              { "type": "Skeleton", "modifier": { "height": 56 } }
            ]
          },
          {
            "type": "LazyColumn",
            "spacing": 8,
            "modifier": { "weight": 1 },
            "when": { "type": "not", "operand": { "type": "field", "name": "loading_orders" } },
            "dataSource": "orders",
            "itemTemplate": { "type": "ListItem", "title": "{{item.title}}" }
          },
          { "type": "Button", "title": "Add order", "icon": "add", "actionId": "renderer:navigate:add_order" }
        ]
      }
    },
    {
      "id": "add_order",
      "root": {
        "type": "Column",
        "spacing": 12,
        "modifier": { "padding": 16 },
        "children": [
          { "type": "TextField", "label": "Title", "bind": "new_title" },
          {
            "type": "Button",
            "title": "Save",
            "actionId": "operation:create_order",
            "enabledWhen": { "type": "notEmpty", "value": { "type": "field", "name": "new_title" } },
            "loadingWhen": { "type": "field", "name": "saving" }
          },
          {
            "type": "Text",
            "when": { "type": "eq", "left": { "type": "field", "name": "save_error" }, "right": "offline" },
            "content": "You're offline. Try again.",
            "textFormat": { "intent": "Error" }
          }
        ]
      }
    }
  ]
}
```

---

## Gateway Operation Handler

One handler in `features/<name>/ui` that forwards operations to your backend via a use case (`/synapse:network`, `/synapse:data-boundaries`):

```kotlin
internal class GatewayOperationHandler(
    private val runOperation: RunSduiOperationUseCase,
) : OperationHandler {

    override suspend fun execute(name: String, input: ActionPayload): OperationOutcome =
        when (val result = runOperation.execute(name, input.toJsonObject().toString())) {
            is SduiOperationResult.Success -> OperationOutcome.Success(result.recordsJson.toRecords())
            is SduiOperationResult.Failure -> OperationOutcome.Failure(result.code)
        }

    private fun String.toRecords(): List<DataRecord> =
        Json.decodeFromString<List<Map<String, JsonElement>>>(this)
}
```

Keep native bindings (purchase, restore, share) matched before falling through to the gateway, and list native operation names in `RendererCapabilities(operations = ...)`.

---

## Tabs, `Scaffold.children`, `Section` & Row Checkboxes

```json
{
  "requires": { "minSchemaVersion": 8 },
  "theme": { "brand": "#1B2A4A", "neutral": "Warm" },
  "navigation": {
    "tabs": [
      { "page": "trip", "label": "Trip", "icon": "map" },
      { "page": "packing", "label": "Packing", "icon": "luggage" }
    ]
  },
  "data": {
    "collections": {
      "packing": {
        "schema": { "name": "string", "packed": "boolean" },
        "initialData": [
          { "name": "Passports", "packed": false },
          { "name": "Umbrella", "packed": true }
        ]
      }
    }
  },
  "pages": [
    {
      "id": "trip",
      "root": {
        "type": "Column",
        "modifier": { "padding": 16 },
        "children": [
          { "type": "Text", "content": "Paris and Lyon", "style": "H1" }
        ]
      }
    },
    {
      "id": "packing",
      "root": {
        "type": "Scaffold",
        "topBar": { "type": "TopNavBar", "title": "Packing" },
        "children": [
          {
            "type": "Column",
            "modifier": { "verticalScroll": true, "paddingHorizontal": 16 },
            "children": [
              {
                "type": "Section",
                "title": "To pack",
                "grouped": true,
                "dataSource": "packing",
                "filter": { "type": "eq", "left": { "type": "item", "path": "packed" }, "right": false },
                "emptyText": "All packed",
                "itemTemplate": { "type": "ListItem", "title": "{{item.name}}", "check": "item.packed" }
              },
              {
                "type": "Section",
                "title": "Packed",
                "grouped": true,
                "dataSource": "packing",
                "filter": { "type": "eq", "left": { "type": "item", "path": "packed" }, "right": true },
                "itemTemplate": { "type": "ListItem", "title": "{{item.name}}", "check": "item.packed" }
              }
            ]
          }
        ]
      }
    }
  ]
}
```
