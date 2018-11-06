# Elements description

### conditionals
- expected a list with **n >= 0** conditions.

### conditions

**`conditional[n].condition`**

- `devices` (list of strings / Optional): contains the device_id of the devices that will process this rule if this field is not declared all devices registered in the project will be related with the rule.
- `channel` (string): topic where the value will be received.
- `type` (string): can be `str`, `float`, `bool` or `int`.
- `operator` (string): can be `==`, `!=`, `>`, `<`, `>=` or `=>`.
- `equated` (string or int): the value that will be compared to the amount received.

**`conditional[n].statment`**

_executed if the condition is true._

- `channel` (string): topic where the `value` will be delivered.
- `value` (string or int): value to be sent.
- `type` (string): can be `str`, `float`, `bool` or `int`.

Example:

```
{
    "conditionals": [
        {
            "condition": {
                "channel": "/control/power/",
                "type": "bool",
                "operator": "==",
                "equated": "true"
            },
            "statement": {
                "channel": "/power/",
                "value": "true",
                "type": "bool"
            }
        },
        {
            "condition": {
                "devices": ["DEVICE_ID", "DEVICE_ID2"],
                "channel": "/temperature/",
                "type": "int",
                "operator": "<=",
                "equated": "10"
            },
            "statement": {
                "channel": "/notification/",
                "value": "Alert!",
                "type": "str"
            }
        }
    ]
}
```