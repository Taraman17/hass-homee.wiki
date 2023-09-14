Welcome to the homee for HomeAssistant wiki!

Here we collect information about the various Devices available in homee.

Each device is identified by a device profile and attributes of different types. 
These attributes have a set of properties, of which some are common to all in homee and some transport the data important for HA to represent them.

The common ones are:
```js
{
    'id': 186,
    'node_id': 15,
    'instance': 0,
    'current_value': 0.0,
    'target_value': 0.0,
    'last_value': 0.0,
    'state': 1,
    'last_changed': 1681499575,
    'changed_by': 1,
    'changed_by_id': 0,
    'based_on': 1,
    'options': {
        'history': {
            'day': 35,
            'week': 5,
            'month': 1,
        }
    }
}
```
These are omitted in the Device pages, because every attribute has them and hence we can assume they are present. Also they are set by homee and therefore read only.  
Only exception is the history in options. Here if the attribute has an 'options' property on the device page, you can assume the history is present.