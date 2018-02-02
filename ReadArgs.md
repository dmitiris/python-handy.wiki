readargs(args, arg_structure) function.<br>
* args - a list of arguments, e.g. <i>argv</i>
* arg_structure - a dictionary describing what arguments we are expecting and how. Example:<br>
    arg_structure = {
        0 : {
            "names": ['-a', '--auto', '--automatic'],
            "default": False,
            "paired" : False,
            "type": None
        },
        1 : {
            "names": ['-f', '--file'],
            "default": None,
            "paired": True,
            "type": 'str'
        }
    }

whatever