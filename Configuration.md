> [!NOTE]
>
> NixOS users should see [[NixOS]] for NixOS-specific setup.

Howdy Next stores its main configuration in:

```text
/etc/howdy/config.ini
```

Use the CLI editor:

```bash
sudo howdy config
```

> [!WARNING]
>
> Prefer `sudo howdy config` over editing `config.ini` directly. If a manually edited configuration
> is rejected, see [[Troubleshooting]].

## Recommended Tuning Flow

1. Select the correct camera with `sudo howdy config`.

Use a stable `/dev/v4l/by-id/*` or `/dev/v4l/by-path/*` path when possible.

2. Test recognition:

```bash
sudo howdy test
```

3. If the camera opens but recognition fails, adjust preprocessing first:

```ini
clahe_enabled
clahe_clip_limit
dark_threshold
```

4. Test again with `sudo howdy test`.

5. If face detection is still weak, adjust:

```ini
yunet_score_threshold
```

Lower values may detect more difficult frames, but can increase false detections.

6. If detection works but matching fails, adjust:

```ini
sface_threshold
```

Lowering the threshold makes matching easier but less strict. Raising it reduces false positives but
can make recognition fail more often.

7. Only enable PAM integration after command-line recognition works reliably.

See [[PAM Integration]].

## Other Configuration Options

For the complete configuration reference, including defaults, valid values, and option descriptions,
see `howdy.ini(5)`:

```bash
man howdy.ini
```
