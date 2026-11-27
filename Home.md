> [!NOTE]
> NixOS users should see [[NixOS]] for NixOS-specific setup.

Howdy Next is not a drop-in replacement for every legacy Howdy setup. If you are migrating from the
original Howdy, review the current configuration and PAM setup before enabling facial
authentication.

## Reference Manuals

The installed man pages are the authoritative reference for commands, options, and PAM behavior:

- `man howdy` (`howdy(1)`) — CLI commands (`add`, `list`, `remove`, `clear`, `disable`, `set`,
  `snapshot`, `test`) and flags
- `man howdy.ini` (`howdy.ini(5)`) — all configuration sections, defaults, and valid ranges
- `man pam_howdy` (`pam_howdy(8)`) — `workaround=` modes, PAM setup, and security notes

## Installation

### Arch Linux

Install the latest stable release from the AUR:

```bash
paru -S howdy-next
```

Or follow the development branch:

```bash
paru -S howdy-next-git
```

Do not mix a manual source install with AUR package files.

### Arch Linux ARM

Both AUR packages (`howdy-next` and `howdy-next-git`) support `aarch64`. ARM camera stacks vary by
device and kernel — share working setups via
[GitHub Issues](https://github.com/nathawatc/howdy-next/issues).

<details>
<summary><h3>Apple Silicon (Asahi) — MacBook Pro 13&quot; M1</h3></summary>

Reported working on `MacBookPro17,1` (Arch Linux ARM, Asahi kernel, `aarch64`, `howdy-next`
3.4.2-4 from the AUR; reported in
[issue #31](https://github.com/nathawatc/howdy-next/issues/31)):

- **Camera**: Built-in FaceTime HD (`apple-isp`, NV12 only, RGB-only with no IR emitter).
- **Config**: Set `device_path = /dev/v4l/by-path/platform-22a000000.isp-video-index0` with no
  other config changes. The first frame is dark while auto-exposure settles, then recognition
  matches reliably.
- **Verified flows**: Enrollment, `sudo` (`workaround=native`), and the Omarchy lock screen (see
  [[Lock Screens]]).

> **Warning:** RGB-only cameras have no IR emitter and offer no protection against photos or
> screens. Always keep password fallback enabled.

</details>

<details>
<summary><h3>Surface Laptop 7</h3></summary>

Reported working on Surface Laptop 7 (Arch Linux ARM, `aarch64`, `howdy-next` 3.4.2-4; verified
via [omarchy-dragon-sl7#33](https://github.com/qBitnaut/omarchy-dragon-sl7/pull/33)):

- **Camera**: Built-in IR camera.
- **Verified flows**: `sudo` and the Omarchy lock screen (see [[Lock Screens]]).

</details>

## Quickstart

1. Download the face-detection and recognition ONNX models:

```bash
sudo howdy download-models
```

2. Configure the camera using a stable `/dev/v4l/by-id/*` or `/dev/v4l/by-path/*` path:

```bash
sudo howdy config
```

See [[Configuration]] for the recommended tuning order.

3. Enroll your face model:

```bash
sudo howdy add
```

4. Test recognition outside PAM before changing any PAM file:

```bash
sudo howdy test
```

5. Once recognition is reliable, enable PAM via [[PAM Integration]] and [[Lock Screens]].

For model management (`list`, `remove`, `clear`, `-U USER`) and temporary disabling
(`sudo howdy disable 1`), see `man howdy`. If setup or testing fails, see [[Troubleshooting]].

## Wiki Pages

- [[CMake Flags]] — CMake configure options and default paths
- [[Configuration]] — camera and recognition tuning order
- [[PAM Integration]] — shared PAM stack and graphical prompts
- [[Lock Screens]] — per-locker PAM configs (Waylock, Omarchy)
- [[Polkit 127 Compatibility]] — systemd device sandbox drop-in
- [[NixOS]] — flake input, module options, and declarative PAM
- [[Troubleshooting]] — symptom-driven diagnostics

> [!WARNING]
> Facial recognition is weaker than password authentication. Keep password authentication
> available as a fallback and never use Howdy as the sole authentication method.
