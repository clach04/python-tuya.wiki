A collection of schemas showing different ids and parameter.

If you add any entries, please pretty print the entries to be indented and sorted on key. E.g. in Python:

    json.dumps(schema, indent=4, sort_keys=True)

## RGB Bulb

Unknown device:

    {
        "schema": [
            {
                "code": "led_switch", 
                "desc": "", 
                "iconname": "icon-dp_power", 
                "id": 1, 
                "mode": "rw", 
                "name": "??", 
                "property": {
                    "type": "bool"
                }, 
                "type": "obj"
            }, 
            {
                "code": "work_mode", 
                "desc": "", 
                "iconname": "icon-dp_mode", 
                "id": 2, 
                "mode": "rw", 
                "name": "????", 
                "property": {
                    "range": [
                        "white", 
                        "colour", 
                        "scene", 
                        "scene_1", 
                        "scene_2", 
                        "scene_3", 
                        "scene_4"
                    ], 
                    "type": "enum"
                }, 
                "type": "obj"
            }, 
            {
                "code": "bright_value", 
                "desc": "", 
                "iconname": "icon-dp_sun", 
                "id": 3, 
                "mode": "rw", 
                "name": "???", 
                "property": {
                    "max": 255, 
                    "min": 25, 
                    "scale": 0, 
                    "step": 1, 
                    "type": "value", 
                    "unit": ""
                }, 
                "type": "obj"
            }, 
            {
                "code": "temp_value", 
                "desc": "", 
                "iconname": "icon-dp_light", 
                "id": 4, 
                "mode": "rw", 
                "name": "???", 
                "property": {
                    "max": 255, 
                    "min": 0, 
                    "scale": 0, 
                    "step": 1, 
                    "type": "value", 
                    "unit": ""
                }, 
                "type": "obj"
            }, 
            {
                "code": "colour_data", 
                "desc": "rgbhsv", 
                "id": 5, 
                "mode": "rw", 
                "name": "?????", 
                "property": {
                    "maxlen": 14, 
                    "type": "string"
                }, 
                "type": "obj"
            }, 
            {
                "code": "scene_data", 
                "desc": "rgbhsv", 
                "id": 6, 
                "mode": "rw", 
                "name": "?????", 
                "property": {
                    "maxlen": 14, 
                    "type": "string"
                }, 
                "type": "obj"
            }, 
            {
                "code": "flash_scene_1", 
                "desc": "", 
                "id": 7, 
                "mode": "rw", 
                "name": "????", 
                "property": {
                    "maxlen": 14, 
                    "type": "string"
                }, 
                "type": "obj"
            }, 
            {
                "code": "flash_scene_2", 
                "desc": "", 
                "id": 8, 
                "mode": "rw", 
                "name": "????", 
                "property": {
                    "maxlen": 44, 
                    "type": "string"
                }, 
                "type": "obj"
            }, 
            {
                "code": "flash_scene_3", 
                "desc": "", 
                "id": 9, 
                "mode": "rw", 
                "name": "????", 
                "property": {
                    "maxlen": 14, 
                    "type": "string"
                }, 
                "type": "obj"
            }, 
            {
                "code": "flash_scene_4", 
                "desc": "", 
                "id": 10, 
                "mode": "rw", 
                "name": "????", 
                "property": {
                    "maxlen": 44, 
                    "type": "string"
                }, 
                "type": "obj"
            }
        ]
    }
