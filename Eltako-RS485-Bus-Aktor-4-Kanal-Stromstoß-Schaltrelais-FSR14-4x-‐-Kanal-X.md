## Note:
This relais registers a seperate device in homee for each of its 4 channels.

## Profile:
16 / ON_OFF_SWITCH

## Support:
Complete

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

### Type: ON_OFF = 1
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 1,
    'unit': 'n%2Fa',
    'step_value': 1.0,
    'editable': 1,
    'type': 1,
    'data': '',
    'name': '',
    'options': {
        'can_observe': [],
        'automations': ['toggle'],
        'history': {
            'day': 35,
            'week': 5,
            'month': 1,
            'stepped': True
        }
    }
}
```