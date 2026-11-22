> [!NOTE]
>
> NixOS users should see [[NixOS]] for NixOS-specific setup.

Howdy Next stores its configuration in `/etc/howdy/config.ini`. For the complete list of sections,
options, defaults, and valid ranges, read the manual:

```bash
man howdy.ini
```

Edit settings with `sudo howdy config` (or `sudo howdy set KEY VALUE`; see `man howdy`).

> [!WARNING]
>
> Prefer `sudo howdy config` over editing `/etc/howdy/config.ini` directly so file ownership and
> permissions stay intact. If a manual edit is rejected, see [[Troubleshooting]].

## Recommended Tuning Flow

1. Set `[video] device_path` to a stable `/dev/v4l/by-id/*` or `/dev/v4l/by-path/*` camera path.
2. Test recognition outside PAM:

```bash
sudo howdy test
```

3. If the camera opens but detection fails, tune preprocessing first (`clahe_enabled`,
   `clahe_clip_limit`, `dark_threshold`) and re-test.
4. If face detection is still weak on difficult frames, lower `yunet_score_threshold` slightly
   (lower values can increase false detections).
5. If detection works but matching fails or false-matches, adjust `sface_threshold` (higher values
   are stricter for `cosine`; see `man howdy.ini` for metric-specific ranges).
6. Only enable PAM once `sudo howdy test` works reliably.

## See Also

- [[PAM Integration]]
- [[Lock Screens]]
- [[Troubleshooting]]
