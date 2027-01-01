# Known issues

## Installation and updates

- On newer Linux distributions the beta.5 AppImage may fail with missing FFmpeg libraries. Use the tarball with your distribution’s libmpv package. The 0.5.0 AppImage tries system libmpv.so.2 when bundled dependencies are missing.
- Playback.5 skips normal update checks. Upgrade manually on every platform. Its Arch and RPM prompts can also point to incorrect package names. Use the [Linux installation guide](docs/distribution.md#linux-packages) for the next upgrade. The updater fix takes effect once the new build is installed.
- Windows downloads are unsigned. The Mac build is for Apple silicon and has an ad hoc signature without notarization. See [release verification](CODE_SIGNING.md).
- If an older beta starts twice after an upgrade, check the OS startup list for duplicate entries pointing to this app. Keep entries for any separate music app you use.

## Playback

- Rapidly scrolling Shorts can outrun preloading, especially on low-memory devices. Allow the next clip and its details to load. With comments open, scroll over the video to switch clips.
- Recovery after a connection loss depends on the stream. If playback stays stuck after reconnecting, select **Try again**. Live streams without DVR may resume at the live edge.
- On Linux, if the video area stays black or shows scattered picture fragments while audio plays normally, compare these three rendering modes before reporting it. See [issue #6](https://github.com/manish0467/youtube-rs/issues/6) for the ongoing investigation. Use the same video and quality for each test, and fully quit Rsht between runs, including from the system tray. Neither alternative mode is guaranteed to fix the issue.
  1. **Default OpenGL:** Keep **Settings > Advanced > Draw with Vulkan** turned off. Play the video and note whether the picture is complete and moving, black, or shows scattered fragments.
  2. **Vulkan:** Enable **Settings > Advanced > Draw with Vulkan**, fully quit Rsht, reopen it, and replay the video. Note whether the picture behavior changes.
  3. **Software OpenGL:** Turn **Draw with Vulkan** back off and fully quit Rsht again. On Linux package installations where the `youtube-rs` command is available, launch Rsht from a terminal and replay the video (this command may not apply unchanged to AppImage or extracted binary installs):

     ```sh
     LIBGL_ALWAYS_SOFTWARE=1 youtube-rs
     ```

     Software OpenGL uses CPU rendering and may be slower. The override ends when you quit that instance. After testing, restore your original **Draw with Vulkan** setting, fully quit Rsht, and relaunch it normally.

  When commenting on [issue #6](https://github.com/manish0467/youtube-rs/issues/6) or opening a new report, include your Rsht version, Linux distribution and desktop environment, GPU model, graphics driver and Mesa version (where applicable), X11 or Wayland session, package or installation type, what you saw in each mode, and whether resizing the window changes the picture. Redact private information, account details, tokens and signed URLs from logs and screenshots.

## Reporting a problem

[Open an issue](https://github.com/manish0467/youtube-rs/issues/new/choose) with the version, operating system, package type, reproduction steps and expected result. Remove account details and signed URLs from screenshots. Report sensitive problems [privately](SECURITY.md).
