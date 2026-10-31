> [!NOTE]
>
> NixOS users should see [[NixOS]] for NixOS-specific setup.

On polkit 127 and later, graphical authorization prompts may need an additional systemd drop-in so
Howdy can access the camera and, when configured, `/dev/uinput`.

> [!NOTE]
>
> The AUR package installs the required drop-in automatically. Manual action is only needed for a
> manual installation or if the packaged drop-in was removed or overridden.

## Compatibility Drop-In

Create a drop-in for `polkit-agent-helper@.service` containing:

```ini
[Service]
PrivateDevices=no
DeviceAllow=char-video4linux rw
DeviceAllow=/dev/uinput rw
```

Then reload systemd:

```bash
sudo systemctl daemon-reload
```

> [!WARNING]
>
> This relaxes the device sandbox only for the polkit authentication helper. Do not copy the drop-in
> to unrelated services.

## PAM Setup

Graphical polkit prompts may not provide a usable terminal for `workaround=native`.
If Howdy should stop a concurrent graphical password prompt, use:

```pam
auth  sufficient  pam_howdy.so workaround=native-input
```

For the exact `workaround=` behavior and security considerations, see `pam_howdy(8)`:

```bash
man pam_howdy
```

See [[PAM Integration]] for PAM ordering guidance.

## Test

Trigger a polkit authentication request:

```bash
pkexec true
```

If command-line authentication works but graphical polkit authentication does not, see
[[Troubleshooting]].
