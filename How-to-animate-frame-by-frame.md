```python
def on_timeline_new_frame(timeline, frame_num, your_own_callback_lpar):
    # ...
    # your animation code
    # ...


tl = Clutter.Timeline()
tl.set_duration( 4000 )  # milliseconds
tl.connect('new-frame', on_timeline_new_frame, your_own_callback_lpar)

tl.set_loop(True)
tl.start()
```