Animations can now start in a paused state
-------------------------------------------

`.Animation` now accepts a *paused* keyword argument. When set to True, the
animation still draws its initial frame when the figure is first drawn, but
its event source is not started until `.Animation.resume` is called. This
makes it possible to create an animation in a paused state without reaching
into private API. Additionally, `.TimerBase.is_running` was added to query
whether a timer is currently running.

::

    ani = FuncAnimation(fig, update, frames=10, paused=True)
    ani.event_source.is_running()  # False
    ani.resume()
    ani.event_source.is_running()  # True
