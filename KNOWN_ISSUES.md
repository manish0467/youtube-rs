# Known issues

## Installation and updates

- On newer Linux distributions the beta.5 AppImage may fail with missing FFmpeg libraries. Use the tarball with your distribution’s libmpv package. The 0.5.0 AppImage tries system libmpv.so.2 when bundled dependencies are missing.
- Playback.5 skips normal update checks. Upgrade manually on every platform. Its Arch and RPM prompts can also point to incorrect package names. Use the [Linux installation guide](docs/distribution.md#linux-packages) for the next upgrade. The updater fix takes effect once the new build is installed.
- Windows downloads are unsigned. The Mac build is for Apple silicon and has an ad hoc signature without notarization. See [release verification](CODE_SIGNING.md).
- If an older beta starts twice after an upgrade, check the OS startup list for duplicate entries pointing to this app. Keep entries for any separate music app you use.

## Playback

- Rapidly scrolling Shorts can outrun preloading, especially on low-memory devices. Allow the next clip and its details to load. With comments open, scroll over the video to switch clips.
- Recovery after a connection loss depends on the stream. If playback stays stuck after reconnecting, select **Try again**. Live streams without DVR may resume at the live edge.

## Reporting a problem

[Open an issue](https://github.com/manish0467/youtube-rs/issues/new/choose) with the version, operating system, package type, reproduction steps and expected result. Remove account details and signed URLs from screenshots. Report sensitive problems [privately](SECURITY.md).
