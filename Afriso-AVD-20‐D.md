## Profile:
3006 / RADIATOR_THERMOSTAT

## Support:
No (Setup Error)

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

### Type: BATTERY_LOW_ALARM = 69
```js
{
	'instance': 0,
	'minimum': 0,
	'maximum': 1,
	'unit': 'n%2Fa',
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

### Type: TEMPERATURE = 5
```js
{
	'instance': 0,
	'minimum': 10,
	'maximum': 30,
	'unit': '%C2%B0C',
	'step_value': 0.1,
	'editable': 0,
	'type': 5,
	'data': '',
	'name': '',
	'options': {
		'history': {}
	}
}
```

### Type: TARGET_TEMPERATURE = 6
```js
{
	'instance': 0,
	'minimum': 10,
	'maximum': 30,
	'unit': '%C2%B0C',
	'step_value': 0.1,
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
	'data': '53',
	'name': '',
	'options': {
		'automations': ['reset'],
		'history': {
			'stepped': True
		}
	}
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
		'history': {}
	}
}
```

### Type: MANUAL_OPERATION = 91
```js
{
	'instance': 0,
	'minimum': 0,
	'maximum': 1,
	'unit': 'n%2Fa',
	'step_value': 1.0,
	'editable': 1,
	'type': 91,
	'data': '',
	'name': ''
}
```

### Type: WAKE_UP_INTERVAL = 29
```js
{
	'instance': 0,
	'minimum': 5,
	'maximum': 20,
	'unit': 'min',
	'step_value': 5.0,
	'editable': 1,
	'type': 29,
	'data': '',
	'name': ''
}
```

### Type: DISPLAY_ORIENTATION = 90
```js
{
	'instance': 0,
	'minimum': 0,
	'maximum': 270,
	'unit': '%C2%B0',
	'step_value': 90.0,
	'editable': 1,
	'type': 90,
	'data': '',
	'name': ''
}
```

### Type: FEED_TEMPERATURE = 89
```js
{
	'instance': 0,
	'minimum': 20,
	'maximum': 80,
	'unit': '%C2%B0C',
	'step_value': 1.0,
	'editable': 0,
	'type': 89,
	'data': '',
	'name': '',
	'options': {
		'history': {}
	}
}
```