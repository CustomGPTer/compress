Compress 1.1.3.

- If Android's restore or delete confirmation can't open, the bin list is no longer emptied: only entries whose video really is gone are removed, the rest stay so you can try again.
- Private copies of shared videos that you cleared or replaced without compressing are now tidied up, at the next start at the latest. Copies used by queued or running jobs are kept.
- Recovering an output after an interruption now checks that the gallery really published it.

**Download `Compress.apk` below.** It needs Android 10 or later on a 64-bit phone and installs over 1.1.2, keeping everything.

`compress-encoder-sources.zip` is the source code of the FFmpeg, x264 and x265 encoder that is built into the app, provided under the GNU General Public License. You do not need it to use the app.

`Compress-1.1.3-source.zip` is the source code of Compress itself for this version, provided under the GNU General Public License version 3.
