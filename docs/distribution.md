# Download and install Rsht

Choose a file from the [releases page](https://github.com/manish0467/youtube-rs/releases). Private releases are visible only to accounts with repository access. If you see a 404, check that you are signed into the right account.

| Computer | File | Install or upgrade |
| --- | --- | --- |
| Windows x64 | `youtube-rs-setup-x86_64.exe` | Close the app and run the installer. Use the existing installation folder. |
| Windows x64 portable | `youtube-rs-windows-x86_64.zip` | Extract to a writable folder. Keep the DLL and portable.txt beside the executable. Back up the data folder before upgrading. |
| Apple silicon | `youtube-rs-macos-arm64.dmg` or `.zip` | Quit the app and copy YouTube.app into Applications. Both formats contain the same app. |
| Ubuntu or Debian x64 | `youtube-rs-linux-x86_64.deb` | Run `sudo apt install ./youtube-rs-linux-x86_64.deb` from the download folder. |
| Linux x64 | `youtube-rs-linux-x86_64.AppImage` | Run `chmod +x youtube-rs-linux-x86_64.AppImage`, then open the file. |
| Linux x64 with libmpv | `youtube-rs-linux-x86_64.tar.gz` | Extract with `tar -xzf youtube-rs-linux-x86_64.tar.gz` and run the binary inside. |

Use Windows Installed apps to remove an installed copy, or `sudo apt remove youtube-rs` for the Debian package. For the other formats, remove the extracted app or AppImage. Keep personal data and downloads until you are sure you no longer need them.

## Linux packages

Download one x86_64 package and [SHA256SUMS.txt](https://github.com/manish0467/youtube-rs/releases/download/v0.5.0/SHA256SUMS.txt) from [v0.5.0](https://github.com/manish0467/youtube-rs/releases/tag/v0.5.0) into a clean directory. Run `sha256sum --check --ignore-missing SHA256SUMS.txt` and confirm the chosen filename says OK. The AppImage includes libmpv but still needs compatible system libraries. The other formats use system libmpv. Use a recent distribution with WebKitGTK 4.1, GTK 3 and GStreamer audio plugins.

These are local installs. There is no project APT repository, AUR listing or hosted RPM repository. For upgrades, repeat the installation with the new release and its matching recipe. Keep the current package until you have tested the upgrade.

### Ubuntu and Debian

Install the downloaded DEB with `sudo apt install ./youtube-rs-linux-x86_64.deb`. APT resolves dependencies from your configured repositories. Check the installed version with `dpkg-query -W youtube-rs`. Remove with `sudo apt remove youtube-rs`.

### Arch Linux

Install the verified package with `sudo pacman -U ./youtube-rs-bin-0.5.0-1-x86_64.pkg.tar.zst`.

To build it yourself, save the [PKGBUILD](../packaging/linux/aur/PKGBUILD) and the release tarball together in a new directory. Review the recipe, then run these commands there as a regular user. The local filename lets makepkg verify the archive without downloading it again.

```sh
sudo pacman -S --needed base-devel
cp youtube-rs-linux-x86_64.tar.gz youtube-rs-v0.5.0.tar.gz
makepkg -si
pacman -Q youtube-rs-bin
```

Remove with `sudo pacman -R youtube-rs-bin`.

### Fedora and openSUSE

Install the verified RPM with `sudo dnf install ./youtube-rs-0.5.0-1.x86_64.rpm` on Fedora or `sudo zypper install ./youtube-rs-0.5.0-1.x86_64.rpm` on openSUSE.

To build it yourself, save the [RPM spec](../packaging/linux/rpm/youtube-rs.spec) and release tarball together. Install the build tools with `sudo dnf install rpm-build` or `sudo zypper install rpm-build`. Build as your regular user in that directory. The spec checks the tarball before unpacking it.

```sh
rpmbuild -bb --define "_topdir $PWD/rpmbuild" --define "_sourcedir $PWD" youtube-rs.spec
```

Use the command for your distribution from the same folder. If dependencies are unavailable, try the AppImage.

| Distribution | Install | Remove |
| --- | --- | --- |
| Fedora | `sudo dnf install ./rpmbuild/RPMS/x86_64/youtube-rs-*.rpm` | `sudo dnf remove youtube-rs` |
| openSUSE | `sudo zypper install ./rpmbuild/RPMS/x86_64/youtube-rs-*.rpm` | `sudo zypper remove youtube-rs` |

## Check your download

Compare the full result with the matching filename in SHA256SUMS.txt from the same release. For playback.5 only, use SHA256SUMS-linux-extra.txt for Arch and RPM. Substitute the actual filename as needed.

- Windows PowerShell — `Get-FileHash .\youtube-rs-setup-x86_64.exe -Algorithm SHA256`
- macOS — `shasum -a 256 youtube-rs-macos-arm64.dmg`
- Linux — `sha256sum youtube-rs-linux-x86_64.tar.gz`

If the values differ, discard the download. For a public release with attestations, use `gh attestation verify FILENAME --repo manish0467/youtube-rs` to check its GitHub origin. For a separately signed manifest use `gpg --verify SHA256SUMS.txt.asc SHA256SUMS.txt` with the verified maintainer key. See [signing status](../CODE_SIGNING.md).

## Troubleshooting

See [known issues and workarounds](../KNOWN_ISSUES.md) before upgrading from playback.5.

- **Unknown publisher or blocked launch** — Windows builds are unsigned and Apple has not notarized the macOS app. Leave system protections enabled. If you cannot verify the download, use the [source build instructions](../README.md#building-from-source).
- **Linux startup failure** — Start the binary from a terminal and look for missing shared libraries. If FUSE is unavailable, use the tarball or Debian package. Packages built on newer distributions may require newer system libraries.
- **Black video or high CPU usage** — Toggle hardware video decoding in playback settings and reopen the video.
- **Repeated buffering** — Try Auto quality, then Data saver on a limited connection. Check whether playback works with another video.
- **Missing update** — Get the latest compatible package manually. Earlier beta builds may search for older filenames.

For other problems, [file a bug report](https://github.com/manish0467/youtube-rs/issues/new?template=bug_report.yml). Include the build version, installation format and exact steps. Remove emails, cookies, tokens, private URLs and personal paths from logs and screenshots.
