## scribbletune 1.0.0-alpha.1!

1.0.0-alpha.1 is in development mode currently. Some of the major updates are:
* Use Scribbletune and create music for the browser (no more limited to exporting MIDI files from the terminal)
* [Tone.js](https://tonejs.github.io/) (which is the most excellent wrapper for the WebAudioAPI), is a primary dependency
* Move to [Tonal.js](https://github.com/danigb/tonal) for chord & scale generation (hence all transpose related tasks are now handled directly by Tonal)
* Updated pattern language (x and -) to adapt to Tone's Sequence method
* Add ability to create sessions and channels via Scribbletune to provide a interface that helps create a simplified session view like Ableton Live where channels are created with clips within them in columns and rows are available to play clips across all channels for a particular row.