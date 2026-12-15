# YouTube Bootlegger desktop quick-start

YouTube Bootlegger uses a timestamped set list to turn a YouTube performance into individual, tagged MP3 files. This guide shows the QML desktop edition on Linux. The screenshots use a demo link and locally generated audio.

## 1. Open the app and paste a YouTube link

Launch the desktop app. On first run, wait for the app to finish setting up yt-dlp, FFmpeg and Deno. If setup fails, open **File → Settings…** and check **Runtime tools**. Use **Download missing** to retry or **Verify** to check the tools.

Paste a YouTube watch link or a `youtu.be` link in **YouTube URL**. Wait for the video preview, then confirm the title and duration before entering timestamps.

![Main window with the YouTube URL field above the track list, and metadata and output controls on the right](user-manual/01-main-window.jpg)

## 2. Enter and check your track list

Paste one song per line in **Track List**. Each timestamp marks the start of that song. The app splits at the next timestamp and runs the last track through the end of the recording.

The default **Template** is `%songname% - %mm%:%ss%`. A track list in that format looks like this.

```text
Opening Number - 0:00
Main Set - 0:06
Encore - 0:12
```

Use the **Preview** to check each title and start time. A red row means the line failed to parse. In the screenshot, `0:06 - Main Set` puts the timestamp first while the template expects the song name first. Change the line to `Main Set - 0:06`. If every line starts with the timestamp, change the template to `%mm%:%ss% - %songname%`. For timestamps with an hours component, use `%hh%:%mm%:%ss%` in the relevant position.

![Track list preview with the timestamp-first line highlighted in red](user-manual/02-track-list-format-error.jpg)

## 3. Fill in the tags and choose where to save

Enter the **Artist**. **Album** is optional and defaults to the video title. Use **Browse** under **Output Directory** to pick a folder, or type the path. The app starts with your Music folder.

Check that **Preview** lists all the tracks you expect and shows them in green.

![Corrected preview with three green tracks, an artist and album, and a selected output directory](user-manual/03-ready-to-split.jpg)

## 4. Split the recording and find your MP3s

Click **Start Download & Split**. Watch the **Status Log** for progress and errors. Use **Cancel** if you need to stop an active job. When the **Complete** dialog appears, check the track count and click **OK**.

![Completion dialog confirming that the recording was split into three tracks](user-manual/04-complete.jpg)

Open the output directory and look for the `Artist - Album` subfolder. The sample run produced these files.

```text
Recordings/
└── Workshop Sessions - Live in Studio/
    ├── 01 - Opening Number.mp3
    ├── 02 - Main Set.mp3
    └── 03 - Encore.mp3
```

The MP3s carry title, artist, album and track-number tags. The app also embeds cover art when it can retrieve the video thumbnail.

## Optional settings

Open **File → Settings…** to see where the tools are installed. You can set custom yt-dlp or FFmpeg paths there. For an age-restricted video that you can already watch in a signed-in browser, select that browser under **Browser cookies (for age-restricted videos)**.

![Settings showing executable paths, runtime tool status, and browser cookie options](user-manual/05-settings.jpg)

Scroll to **AI Assistant** to choose a provider. You can complete the entire workflow manually.

- **Find with AI** appears when the track list is empty. With an API model configured, it looks for a timestamped list in the description, chapters or comments. Check the source in the log and review the preview. Use **Undo** if needed. **Find track lists automatically** runs the same search when an eligible video loads with an empty track list.
- **Detect format** appears after you enter a track list. It can suggest a template and metadata. With **Lite (ChatGPT)**, it opens a browser prompt. Copy the suggested template back into the app and check the preview.

![Scrolled Settings showing the AI provider choices and the automatic track-list option](user-manual/06-ai-assistant.jpg)

For more template examples and troubleshooting, open **Help → YouTube Bootlegger Help**.
