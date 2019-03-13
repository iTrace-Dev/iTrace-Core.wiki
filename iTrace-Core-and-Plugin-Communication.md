iTrace Core and the plugins communicate via simple string messages.

iTrace Core notifies plugins of the start of a recording session using a message in the format:

`session_start,[session_id],[output_root_directory]\n`

Once a session begins, subsequent gaze data is transmitted to the plugins in the format:

`gaze,[EventTime],[X Screen Coordinate],[Y Screen Coordinate]\n`

When a recording session has ended, the plugins will receive the following message:

`session_end\n`

All communication is one way (from the Core to the Plugins).