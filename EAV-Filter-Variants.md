This space is to work out all of the possible uses of `type_filter` for EAV "campaign" builders like [Try WQ](https://try.wq.io).

See [wq/wq.db#66](https://github.com/wq/wq.db/issues/66) for background.

## Assumptions
* Models named `Campaign`, `Entity`, `Attribute`, and `Value`
* `Attribute` and `Entity` both have foreign keys pointing at `Campaign`
* `Attribute` also has a boolean field `is_active` and possibly blank text field 'category'
* A `ValueSerializer` subclassing `TypedAttachmentSerializer`, with `type_field` and `type_filter` set, producing the following configuration:

```javascript
config.pages.entity.form = [
    // ...
    {
        "name": "values",
        "type": "repeat",
        "initial": {"type_field": "attribute", "filter": ???},
        "children": [...]
    },
    // ...
];
```

 * The following `Attribute` definitions:

id | name   | is_active | campaign_id | category
---|--------|-----------|-------------|----------
 1 | Width  | True      | 1           | dimension
 2 | Height | True      | 1           | dimension
 3 | Length | False     | 1           | dimension
 4 | Color  | True      | 2           | color
 5 | Size   | False     | 2           | `''`

## Scenarios
How many default attachments (`values`) show up when `/entities/new` is accessed, depending on the value of `filter` in the following scenarios:

status | filter setting | context | current wq.app result | current wq.db result | Preferred result
---|---|---|---|---|---
&check; | `{}` | any | all | all | all
&check; | `campaign_id={{campaign_id}}` | `campaign_id=2` | attrs 4, 5 | attrs 4, 5 | attrs 4, 5
&cross; | `is_active=1` | any | attrs 1,2,4? | none | attrs 1, 2, 4
&cross; | `campaign_id={{campaign_id}}` | `{}`; `foo=bar` | none | [**error**](https://github.com/wq/wq.db/issues/66) | none
&cross; | `campaign_id={{campaign_id}}&is_active=1` | `campaign_id=1` | attrs 1, 2 | none | attrs 1, 2
&cross;?| `category=dimension` | any | attrs 1, 2, 3 ? | none? | attrs 1, 2, 3
&cross;?| `category=''` | any | attr 5? | none? | attr 5?
&cross;?| `category={{category}}` | `category=` | ? | attr 5? | none? attr 5?
&cross;?| `category={{category}}` | `{}`  | ? | none? | none?
&cross;?| `is_active=0` | any | ? | none? | attrs 3, 5?