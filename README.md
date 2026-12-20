# Luna Music Player

A minimal desktop music player built with Python and Tkinter. It searches YouTube, downloads audio as MP3s, plays them locally, and lets you organize songs into playlists.

## What It Does

- **Search & Play:** Searches YouTube via `yt-dlp` and converts audio to 192 kbps MP3 using FFmpeg.
- **Playback Controls:** Play, pause/resume, stop, skip (next/previous), adjust volume, and view the track title and thumbnail.
- **Playlists:** Create persistent playlists, add or remove songs, play all tracks sequentially, shuffle, or sort alphabetically.
- **Local Storage:** Saves playlists (`playlists.json`), play history (`history.csv`), thumbnails, and cached MP3s in `~/LunaMusic`. Non-playlist downloads are capped at the 5 most recent files.

> **Note:** `luna.py` is currently written for Windows (it auto-downloads Windows `ffmpeg.exe`/`ffprobe.exe` binaries and uses `os.startfile` to open the downloads folder).

## How to Use

1. **Install dependencies**

   ```bash
   pip install pillow pygame yt-dlp
   ```

2. **Run the app**

   ```bash
   python luna.py
   ```

   On first launch, a brief splash screen appears and FFmpeg is automatically downloaded to `ffmpeg-bin/` if not already present.

3. **Search for a song**

   Type a song or artist into the search box and press **Enter** or click **Search**.

4. **Play a track**

   Select a song from the results list, click **Open Playback Controls**, and click **Play**. Use **Pause/Resume**, **Stop**, **<< Prev**, **Next >>**, and the **Volume** slider to control playback.

5. **Use playlists**

   - Click **Create Playlist** to make a new playlist.
   - Select a search result and click **Add to Playlist** to save it.
   - Click **Open Playlist** to view a playlist and use **Play Selected**, **Play All**, **Shuffle**, **Sort Alphabetically**, or **Remove Selected**.

6. **Access downloaded files**

   Click **Open Downloads Folder** to open `~/LunaMusic/downloads`.
