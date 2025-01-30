## Profile:
ENTRANCE_GATE_OPERATOR = 2010

## Support:
Partial

## Attributes:

### Type: OPEN_PARTIAL_IMPULSE = 306
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 1,
    'unit': 'n%2Fa',
    'step_value': 1.0,
    'editable': 1,
    'type': 306,
    'data': '',
    'name': ''
}
```

### Type: UP_DOWN = 135
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 4,
    'unit': 'n%2Fa',
    'step_value': 1.0,
    'editable': 1,
    'type': 135,
    'data': '',
    'name': '',
    'options': {
        'can_observe': [300],
        'automations': ['toggle']
    }
}
```

### Type: POSITION = 15
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 100,
    'unit': '%25',
    'step_value': 1.0,
    'editable': 0,
    'type': 15,
    'data': '',
    'name': '',
    'options': {
        'history': {}
    }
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
        'history': {
            'stepped': True
        }
    }
}

### Type: POLLING_INTERVAL = 88
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 30,
    'unit': 'min',
    'step_value': 1.0,
    'editable': 1,
    'type': 88,
    'data': '',
    'name': ''
}
```