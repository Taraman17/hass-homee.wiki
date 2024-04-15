## Profile: 3006 / RADIATOR_THERMOSTAT

## Support: Partial

## Attributes:

### Type: FIRMWARE_REVISION = 44
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 0,
    'unit': 'text',
    'step_value': 1.0,
    'editable': 0,
    'type': 44,
    'data': '4.61',
    'name': ''
}
```

### Type: SOFTWARE_REVISION = 45
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 0,
    'unit': 'text',
    'step_value': 1.0,
    'editable': 0,
    'type': 45,
    'data': '0.16',
    'name': ''
}
```

### Type: TEMPERATURE = 5
```js
{
    'instance': 0,
    'minimum': -50,
    'maximum': 125,
    'unit': '%C2%B0C',
    'step_value': 1.0,
    'editable': 0,
    'type': 5,
    'data': '',
    'name': '',
    'options': {
        'observes': [388],
        'history': {}
    }
}
```

### Type: TEMPERATURE_OFFSET = 64
```js
{
    'instance': 0,
    'minimum': -5,
    'maximum': 128,
    'unit': '%C2%B0C',
    'step_value': 0.1,
    'editable': 1,
    'type': 64,
    'data': '',
    'name': ''
}
```

### Type: TARGET_TEMPERATURE = 6
```js
{
    'instance': 0,
    'minimum': 8,
    'maximum': 28,
    'unit': '%C2%B0C',
    'step_value': 0.5,
    'editable': 1,
    'type': 6,
    'data': '',
    'name': '',
    'options': {
        'can_observe': [6],
        'automations': ['step'],
        'history': {
            'stepped': True
        }
    }
}
```

### Type: HEATING_MODE = 258
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 4,
    'unit': '',
    'step_value': 1.0,
    'editable': 1,
    'type': 258,
    'data': '',
    'name': ''
}
```

### Type: MANUAL_OPERATION = 91
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 1,
    'unit': '',
    'step_value': 1.0,
    'editable': 1,
    'type': 91,
    'data': '',
    'name': ''
}
```

### Type: CURRENT_VALVE_POSITION = 18
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 100,
    'unit': '%25',
    'step_value': 1.0,
    'editable': 0,
    'type': 18,
    'data': '',
    'name': '',
    'options': {
        'automations': ['step'],
        'history': {}
    }
}
```

### Type: OPEN_WINDOW_DETECTION_SENSIBILITY = 261
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 3,
    'unit': '',
    'step_value': 1.0,
    'editable': 1,
    'type': 261,
    'based_on': 1,
    'data': '',
    'name': ''
}
```

### Type: DISPLAY_ORIENTATION = 90
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 180,
    'unit': '%C2%B0',
    'step_value': 180.0,
    'editable': 1,
    'type': 90,
    'data': '',
    'name': ''
}
```

### Type: DISPLAY_AUTO_OFF_TIME = 259
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 30,
    'unit': 's',
    'step_value': 5.0,
    'editable': 1,
    'type': 259,
    'data': '',
    'name': ''
}
```

### Type: BACKLIGHT = 260
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 1,
    'unit': '',
    'step_value': 1.0,
    'editable': 1,
    'type': 260,
    'data': '',
    'name': ''
}
```

### Type: BATTERY_LEVEL = 8
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 100,
    'unit': '%25',
    'step_value': 1.0,
    'editable': 0,
    'type': 8,
    'data': '',
    'name': '',
    'options': {
        'history': {}
    }
}
```

### Type: BATTERY_LOW_ALARM = 69
```js
{
    'instance': 0,
    'minimum': 0,
    'maximum': 1,
    'unit': '',
    'step_value': 1.0,
    'editable': 0,
    'type': 69,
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