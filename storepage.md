A collection of interactive media control widgets powered by the ModBros media plugin. Control playback, adjust volume, and navigate tracks directly from your dashboard with fully customizable icons, colors, and styles.

#### Playing Control

A play/pause toggle button that reflects the current playback state of your media player in real time.
The button reads the playing metric from the media plugin and automatically switches between the play and pause action depending on whether media is currently playing or paused.
Ideal for placing on your dashboard to start or stop playback without switching windows.

**Requires:** ModBros media plugin (Boolean playing metric, play action, pause action)

#### Volume Control

A button displaying the current system volume level that toggles mute and unmute on click.
The widget reads both the volume and mute metrics from the media plugin, showing the live volume percentage and reflecting the muted state visually.
Perfect for quickly silencing or restoring audio straight from your dashboard.

**Requires:** ModBros media plugin (Numeric volume metric, Boolean mute metric)

#### Media Control

A single icon button that triggers a specific media action when clicked.
Choose from play, pause, next track, or previous track to assign any media command to an individual button.
Combine multiple Media Control widgets side by side to build a full custom media control bar on your dashboard.

**Requires:** ModBros media plugin (corresponding media action)
