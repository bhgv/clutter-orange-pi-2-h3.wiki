```python
def clutter_quit(*a):  # your callback
    Clutter.main_quit()


def _extract_handler_and_args(obj_or_map, handler_name):
    handler = None

    if handler_name == "clutter_main_quit": # test for signal name from your clutter script
        handler = clutter_quit              # and select corresponding callback
    args = ()
    return handler, args

def _builder_connect_callback(builder, gobj, signal_name, handler_name, connect_obj, flags, obj_or_map):
    handler, args = _extract_handler_and_args(obj_or_map, handler_name)

    after = flags & GObject.ConnectFlags.AFTER
    if connect_obj is not None:
        if after:
            gobj.connect_object_after(signal_name, handler, connect_obj, *args)
        else:
            gobj.connect_object(signal_name, handler, connect_obj, *args)
    else:
        if after:
            gobj.connect_after(signal_name, handler, *args)
        else:
            gobj.connect(signal_name, handler, *args)

def connect_signals(self, obj_or_map):
    self.connect_signals_full(_builder_connect_callback, obj_or_map)


# ... your code
script = Clutter.Script()
script.load_from_file( "ui.json")
stage = script.get_object("stage")
connect_signals( script, stage )
# ... your code
```