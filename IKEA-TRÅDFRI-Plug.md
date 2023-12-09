## Profile: 10 / ON_OFF_PLUG

## Attributes:

### Type: LINK_QUALITY = 33
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 4,
    'current_value': 2.0,
    'unit': 'n%2Fa',
    'step_value': 1.0,
    'editable': 0,
    'type': 33,
    'data': '',
    'name': ''
}
```

### Type: SOFTWARE_REVISION = 45
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 0,
    'current_value': 0.0,
    'unit': 'text',
    'step_value': 1.0,
    'editable': 0,
    'type': 45,
    'data': 'V32 (2.0.019)',
    'name': ''
}
```

### Type: IDENTIFICATION_MODE = 170
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 1,
    'current_value': 0.0,
    'unit': 'n%2Fa',
    'step_value': 1.0,
    'editable': 1,
    'type': 170,
    'data': '',
    'name': ''
}
```

### Type: RESTORE_LAST_KNOWN_STATE = 133
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 1,
    'current_value': 0.0,
    'unit': 'n%2Fa',
    'step_value': 1.0,
    'editable': 1,
    'type': 133,
    'data': '',
    'name': ''
}
```

### Type: ON_OFF = 1
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 1,
    'current_value': 0.0,
    'unit': 'n%2Fa',
    'step_value': 1.0,
    'editable': 1,
    'type': 1,
    'data': '',
    'name': '',
    'options': {
        'can_observe': [300],
        'automations': ['toggle'],
        'history': {
            'stepped': True
        }
    }
}
```

### Type: DIMMING_LEVEL = 2
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 100,
    'current_value': 100.0,
    'unit': '%25',
    'step_value': 1.0,
    'editable': 1,
    'type': 2,
    'data': '',
    'name': '',
    'options': {
        'automations': ['step', 'fade']
    }
}
```
