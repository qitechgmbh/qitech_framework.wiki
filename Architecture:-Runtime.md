# Architecture of the Runtime

A Runtime has exactly one controller session. The Runtime does not buffer or discard reports. If the controller cannot receive reports or the session is disconnected, the Runtime terminates.