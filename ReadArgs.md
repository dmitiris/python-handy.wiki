readargs(args, arg_structure) function.<br>
* _args_ - a list of arguments, argument and value should be separated with '=', e.g. `['readargs.py', '-a', '--file=new.file']`
* _arg_structure_ - a dictionary describing what arguments we are expecting and how. Example:<br>
<pre>    arg_structure = {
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
</pre>
Returns a list of values, e.g. `[True, 'new.file']`