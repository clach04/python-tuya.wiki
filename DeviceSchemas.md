A collection of schemas showing different ids and parameter.

If you add any entries, please pretty print the entries to be indented and sorted on key. E.g. in Python:

    json.dumps(schema, indent=4, sort_keys=True)  # note probably will escape non-ascii characters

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
                "name": "\u5f00\u5173", 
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
                "name": "\u5de5\u4f5c\u6a21\u5f0f", 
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
                "name": "\u4eae\u5ea6\u503c", 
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
                "name": "\u51b7\u6696\u503c", 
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
                "name": "\u5f69\u5149\u6a21\u5f0f\u6570", 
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
                "name": "\u60c5\u666f\u6a21\u5f0f\u6570", 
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
                "name": "\u67d4\u5149\u60c5\u666f", 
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
                "name": "\u7f24\u7eb7\u60c5\u666f", 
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
                "name": "\u70ab\u5f69\u60c5\u666f", 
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
                "name": "\u6591\u6593\u60c5\u666f", 
                "property": {
                    "maxlen": 44, 
                    "type": "string"
                }, 
                "type": "obj"
            }
        ]
    }


## SKYROKU SM-PW701U

Single Switch (110v and 220v):

    [
    {
        "code": "switch_on", 
        "name": "\u5f00\u5173", 
        "iconname": "icon-dp_power2", 
        "mode": "rw", 
        "property": {
            "type": "bool"
        }, 
        "type": "obj", 
        "id": 1, 
        "desc": ""
    }, 
    {
        "code": "countdown", 
        "name": "\u5012\u8ba1\u65f6", 
        "iconname": "icon-dp_time", 
        "passive": True, 
        "mode": "rw", 
        "property": {
            "scale": 0, 
            "min": 0, 
            "max": 86400, 
            "step": 1, 
            "type": "value", 
            "unit": "\u79d2"
        }, 
        "type": "obj", 
        "id": 2, 
        "desc": ""
    }
    ]

## Wuudi SM-S0301-US

4 AC switches 1 USB switch (note usb switch controls 4 USB ports) - 110v:

    [
    {
        "code": "switch_s1", 
        "name": "\u5f00\u5173s1", 
        "mode": "rw", 
        "property": {
            "type": "bool"
        }, 
        "type": "obj", 
        "id": 1, 
        "desc": ""
    }, 
    {
        "code": "switch_s2", 
        "name": "\u5f00\u5173s2", 
        "mode": "rw", 
        "property": {
            "type": "bool"
        }, 
        "type": "obj", 
        "id": 2, 
        "desc": ""
    }, 
    {
        "code": "switch_s3", 
        "name": "\u5f00\u5173s3", 
        "mode": "rw", 
        "property": {
            "type": "bool"
        }, 
        "type": "obj", 
        "id": 3, 
        "desc": ""
    }, 
    {
        "code": "switch_s4", 
        "name": "\u5f00\u5173s4", 
        "mode": "rw", 
        "property": {
            "type": "bool"
        }, 
        "type": "obj", 
        "id": 4, 
        "desc": ""
    }, 
    {
        "code": "switch_usb", 
        "name": "\u5f00\u5173usb", 
        "mode": "rw", 
        "property": {
            "type": "bool"
        }, 
        "type": "obj", 
        "id": 5, 
        "desc": ""
    }, 
    {
        "code": "switch_all", 
        "name": "\u5168\u90e8\u5f00\u5173\u63a7\u5236", 
        "mode": "rw", 
        "property": {
            "scale": 0, 
            "min": 0, 
            "max": 1, 
            "step": 1, 
            "type": "value", 
            "unit": "m"
        }, 
        "type": "obj", 
        "id": 6, 
        "desc": ""
    }
    ]



