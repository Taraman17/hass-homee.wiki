## Profile:
3019 / VENTILATION_CONTROL

## Support:
Partial

## Attributes:

### Type: LINK_QUALITY = 33
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 4,
    'unit': 'n%2Fa',
    'step_value': 1.0,
    'editable': 0,
    'type': 33,
    'data': '',
    'name': ''
}

```

### Type: VENTILATION_LEVEL = 99
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 8,
    'unit': 'n%2Fa',
    'step_value': 1.0,
    'editable': 1,
    'type': 99,
    'data': '',
    'name': '',
    'options': {
        'automations': ['step'],
        'history': {
            'stepped': True
        }
    }
}
```

### Type: VENTILATION_MODE = 100
Manuell, Automatik, Sommer
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 2,
    'unit': 'n%2Fa',
    'step_value': 1.0,
    'editable': 1,
    'type': 100,
    'data': '',
    'name': ''
}
```

### Type: INDOOR_TEMPERATURE = 98
```js
{
    'instance': 0,
    'minimum': -64,
    'maximum': 63,
    'unit': '%C2%B0C',
    'step_value': 1.0,
    'editable': 0,
    'type': 98,
    'data': '',
    'name': '',
    'options': {
        'history': {}
    }
}
```

### Type: OUTDOOR_TEMPERATURE = 97
```js
{
    'instance': 0,
    'minimum': -64,
    'maximum': 63,
    'unit': '%C2%B0C',
    'step_value': 1.0,
    'editable': 0,
    'type': 97,
    'data': '',
    'name': '',
    'options': {
        'history': {}
    }
}
```

### Type: INDOOR_RELATIVE_HUMIDITY = 96
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 100,
    'unit': '%25',
    'step_value': 1.0,
    'editable': 0,
    'type': 96,
    'data': '',
    'name': '',
    'options': {
        'history': {}
    }
}
```

### Type: OUTDOOR_RELATIVE_HUMIDITY = 95
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 100,
    'unit': '%25',
    'step_value': 1.0,
    'editable': 0,
    'type': 95,
    'data': '',
    'name': '',
    'options': {
        'history': {}
    }
}
```
### Type: INTAKE_MOTOR_REVS = 102
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 4095,
    'unit': '1%2Fmin',
    'step_value': 1.0,
    'editable': 0,
    'type': 102,
    'data': '',
    'name': ''
}
```

### Type: EXHAUST_MOTOR_REVS = 103
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 4095,
    'unit': '1%2Fmin',
    'step_value': 1.0,
    'editable': 0,
    'type': 103,
    'data': '',
    'name': ''
}
```

### Type: OPERATING_HOURS = 104
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 196605,
    'unit': 'h',
    'step_value': 1.0,
    'editable': 0,
    'type': 104,
    'data': '',
    'name': ''
}
```

### Type: MALFUNCTION_ALARM = 70
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 1,
    'unit': 'n%2Fa',
    'step_value': 1.0,
    'editable': 0,
    'type': 70,
    'data': '',
    'name': '',
    'options': {
        'automations': ['reset'],
        'history': {}
    }
}
```

### Type: REPLACE_FILTER_ALARM = 289
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 1,
    'unit': 'n%2Fa',
    'step_value': 1.0,
    'editable': 0,
    'type': 289,
    'data': '',
    'name': '',
    'options': {
        'automations': ['reset'],
        'history': {
            'stepped': True
        }
    }
}
```

