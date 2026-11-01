# Troubleshooting

> [!NOTE]
>
> NixOS users should see [[NixOS]] for NixOS-specific setup.

> [!NOTE]
>
> Always test Howdy Next outside PAM first.
> Fix camera, model, path, and recognition issues before changing PAM configuration.

## Basic Checks

1. Verify that the required OpenCV ONNX models are installed.

```bash
sudo howdy download-models
```

2. Verify that at least one enrolled face model exists.

```bash
sudo howdy list
```

3. Test recognition outside PAM.

```bash
sudo howdy test
```

4. Open the configuration if changes are needed.

```bash
sudo howdy config
```

Do not continue with PAM debugging until `sudo howdy test` works reliably.

If no graphical display/session environment is available, use `howdy snapshot` as the headless
fallback:

```bash
sudo howdy snapshot
```

## Logs

Check Howdy PAM logs for the current boot:

```bash
journalctl -b -t pam_howdy --no-pager
```

Check broader Howdy-related boot logs:

```bash
journalctl -b --no-pager | grep -i howdy
```

For general system errors:

```bash
journalctl -xe
```

OpenCV warnings can be tested with logging disabled:

```bash
OPENCV_LOG_LEVEL=0 sudo howdy test
```

<details>
<summary><h3>Camera issues</h3></summary>

### Camera Does Not Open

Check the configured camera path:

```bash
sudo howdy config
```

Find:

```ini
device_path = /dev/video2
```

List available video devices:

```bash
ls -l /dev/video*
```

List stable camera paths:

```bash
ls -l /dev/v4l/by-id/
ls -l /dev/v4l/by-path/
```

Prefer `/dev/v4l/by-id/*` or `/dev/v4l/by-path/*` over `/dev/video*` because `/dev/video*` numbering
can change between boots.

Example:

```ini
device_path = /dev/v4l/by-path/pci-0000:00:14.0-usb-0:6:1.0-video-index0
```

Test again:

```bash
sudo howdy test
```

### Wrong Camera Is Used

Systems with both RGB and IR cameras may expose several video devices.

Check the stable-device mappings:

```bash
ls -l /dev/v4l/by-id/
ls -l /dev/v4l/by-path/
```

A camera can also be tested without changing `config.ini`:

```bash
sudo howdy test --device /dev/video2
```

Or with a stable path:

```bash
sudo howdy test --device /dev/v4l/by-id/DEVICE
```

```bash
sudo howdy test --device /dev/v4l/by-path/DEVICE
```

Test likely camera devices until the correct IR camera is found, then set that path as
`device_path`.

### IR Emitters Do Not Turn On

Some IR cameras only enable emitters for specific resolutions or formats.

List supported formats:

```bash
v4l2-ctl -d DEVICE_PATH --list-formats-ext
```

Replace `DEVICE_PATH` with the configured camera path.

If a specific camera profile is required, set a supported width and height:

```ini
frame_width = WIDTH
frame_height = HEIGHT
```

Return to automatic/default profile selection with:

```ini
frame_width = -1
frame_height = -1
```

If the IR emitter is controlled separately from the camera, an external tool such as
`linux-enable-ir-emitter` may be required.

> [!NOTE]
>
> `linux-enable-ir-emitter` is not part of Howdy Next.
> Use it only when the kernel detects the IR camera but the emitter does not turn on automatically.

### Camera Works in Other Applications but Not Howdy Next

Check whether another process is using the camera:

```bash
fuser -v /dev/video2
```

Replace `/dev/video2` with the configured camera device.

Close applications that may hold the camera, then test again:

```bash
sudo howdy test
```

### Camera Image Is Too Large or Slow

Reduce the maximum processed frame height:

```ini
max_height = 320
```

Lower values are faster. Higher values may improve recognition but increase CPU usage.

### Camera Image Is Rotated

Set `rotate` according to the camera orientation:

```ini
rotate = 0
```

Values:

```text
0 = landscape
1 = both
2 = portrait
```

Use `portrait` only for vertically mounted cameras.

### MJPEG Camera Issues

Some cameras require MJPEG for stable capture.

Try:

```ini
force_mjpeg = true
```

Then test:

```bash
sudo howdy test
```

Return to normal decoding if it does not help:

```ini
force_mjpeg = false
```

### Exposure Issues

Use automatic exposure by default:

```ini
exposure = -1
```

Only set manual exposure if the camera supports it and the image is consistently unusable.

### FPS Issues

Use backend-selected FPS by default:

```ini
device_fps = 0
```

Valid values are `0` through `480`.

Only set a manual FPS if the camera requires it.

</details>

<details>
<summary><h3>Recognition issues</h3></summary>

### Face Is Not Detected

Test outside PAM:

```bash
sudo howdy test
```

If `howdy test` cannot start because no graphical display/session environment is available, preserve display-related variables:

```bash
sudo --preserve-env=DISPLAY,XAUTHORITY,WAYLAND_DISPLAY,XDG_RUNTIME_DIR howdy test
```

With `run0`:

```bash
run0 \
  --setenv=DISPLAY="$DISPLAY" \
  --setenv=XAUTHORITY="$XAUTHORITY" \
  --setenv=WAYLAND_DISPLAY="$WAYLAND_DISPLAY" \
  --setenv=XDG_RUNTIME_DIR="$XDG_RUNTIME_DIR" \
  howdy test
```

Preserving these variables may still fail if the graphical session does not allow access from the
elevated process.

Use the headless fallback if a preview window is not needed:

```bash
sudo howdy snapshot
```

If the camera opens but no face is detected, adjust preprocessing first:

```ini
clahe_enabled = true
clahe_clip_limit = 1.25
clahe_tile_grid_size = 8
dark_threshold = 75
```

If the image is low-contrast, enable CLAHE:

```ini
clahe_enabled = true
```

If the image becomes noisy, reduce the clip limit:

```ini
clahe_clip_limit = 1.0
```

Or disable CLAHE:

```ini
clahe_enabled = false
```

If valid IR frames are being rejected as too dark, increase `dark_threshold`.

### Weak IR Frames

Lower the YuNet score threshold:

```ini
yunet_score_threshold = 0.8845
```

Lower values may help weak IR frames, but can increase false detections.

Most users should not need to change:

```ini
yunet_nms_threshold = 0.3
yunet_top_k = 1000
```

### Face Is Detected but Authentication Fails

Check the SFace metric and threshold:

```ini
sface_metric = cosine
sface_threshold = 0.6942
```

For `cosine`, higher scores are better.

Lowering the threshold may make recognition easier but less secure. Raising it may reduce false
positives but can make recognition fail more often.

> [!WARNING]
>
> Do not reduce `sface_threshold` too aggressively.
> Facial recognition is less secure than password authentication.

### Recognition Is Unreliable

Re-add the face model under normal authentication conditions:

```bash
sudo howdy add
```

Use the same camera, lighting, distance, and posture normally used during authentication.

List current enrolled models:

```bash
sudo howdy list
```

Remove a weak model if needed:

```bash
sudo howdy remove <id>
```

Then add a new model:

```bash
sudo howdy add
```

### Recognition Is Too Slow

The scan timeout defaults to:

```ini
timeout = 4
```

Reduce it only after recognition works reliably.

Reduce processed frame size if needed:

```ini
max_height = 320
```

Keep automatic camera profile selection unless a specific profile is required:

```ini
frame_width = -1
frame_height = -1
```

Keep backend-selected FPS unless a specific frame rate is required:

```ini
device_fps = 0
```

### False Positives

Raise the SFace threshold:

```ini
sface_threshold = 0.6942
```

Remove poor enrolled models and add new ones:

```bash
sudo howdy list
sudo howdy remove <id>
sudo howdy add
```

Keep password authentication available as a fallback.

</details>

<details>
<summary><h3>Model issues</h3></summary>

### Required Models Are Missing

Download or verify the required face-detection and recognition models:

```bash
sudo howdy download-models
```

If the command fails, use the reported error and the permission checks below instead of manually
replacing model files.

### No Enrolled Face Model

List models for the current user:

```bash
sudo howdy list
```

For another user:

```bash
sudo howdy -U username list
```

Add a model if none exists:

```bash
sudo howdy add
```

### Enrolled Model Is Rejected

If a saved model is damaged or cannot be loaded, remove it through the CLI and enroll again:

```bash
sudo howdy clear
sudo howdy add
```

Use `-U username` when working with another user's models. If Howdy reports an ownership or path
error, see **Permission and path issues** below.

</details>

<details>
<summary><h3>Snapshot issues</h3></summary>

### Headless Camera Testing

Use `howdy snapshot` when no graphical preview is available:

```bash
sudo howdy snapshot
```

On success, Howdy prints the saved snapshot path.

### Snapshot Cannot Be Written

Check the default log directory and retry:

```bash
ls -ld /var/log/howdy
sudo howdy snapshot
```

If Howdy reports an ownership or permission error, see **Permission and path issues** below.

### Snapshot Camera Capture Fails

A snapshot uses the same camera configuration as normal recognition. Verify the camera first:

```bash
sudo howdy test
sudo howdy snapshot
```

</details>

<details>
<summary><h3>PAM issues</h3></summary>

### Howdy Next Does Not Run from Sudo or Login

Check that Howdy Next works outside PAM:

```bash
sudo howdy test
```

Check PAM logs:

```bash
journalctl -b -t pam_howdy --no-pager
```

If using the shared Arch authentication stack, check:

```text
/etc/pam.d/system-auth
```

For the `system-auth` layout documented in [[PAM Integration]], the Howdy rule is:

```pam
auth       [success=4 default=ignore]  pam_howdy.so         workaround=native
```

Check that the target PAM service includes `system-auth`.

For example:

```pam
auth include system-auth
```

> [!NOTE]
>
> PAM control-flow jump counts depend on the surrounding stack.
> Do not copy a `[success=N ...]` rule into a different PAM layout without adjusting the control
> flow.

### Password Fallback Does Not Appear

Check that existing password authentication rules were not removed.

For the `system-auth` stack documented in [[PAM Integration]], keep the password, faillock, and other
existing PAM rules intact.

The authentication order is:

```pam
auth       [success=4 default=ignore]  pam_howdy.so         workaround=native
auth       [success=3 default=ignore]  pam_unix.so          try_first_pass nullok
auth       [success=2 default=bad]     pam_fprintd.so
```

Successful authentication must still reach:

```pam
pam_faillock.so authsucc
```

Complete failure must still reach:

```pam
pam_faillock.so authfail
```

### Graphical Login Fails

Do not test graphical login first.

Test with a low-risk command:

```bash
sudo -k
sudo true
```

If `sudo` works, then test the target graphical authentication flow.

If graphical login breaks, switch to a TTY and revert the PAM change.

### Lock Screen Does Not Start Recognition

Lock screens and other unprivileged PAM consumers may rely on the installed setuid authentication
helper.

The helper is installed under:

```text
$libexecdir/howdy/howdy-auth-helper
```

For Arch Linux packages, `$libexecdir` is `/usr/lib`, so the installed path is:

```text
/usr/lib/howdy/howdy-auth-helper
```

Check that the helper exists with the expected ownership and setuid bit:

```bash
ls -l /usr/lib/howdy/howdy-auth-helper
```

Check protected source paths:

```bash
ls -ld /etc/howdy
ls -l /etc/howdy/config.ini
ls -ld /etc/howdy/models
```

Check PAM logs:

```bash
journalctl -b -t pam_howdy --no-pager
```

Do not make `/etc/howdy` or `config.ini` world-readable to make an unprivileged lock screen work.

### Lock Screen Does Not Unlock

Some lock screens call PAM before or while collecting a password. Those can use the shared
`system-auth` setup.

Some lock screens collect input before calling PAM. `waylock` is one example. With these lockers,
Howdy cannot run before the lock-screen password entry appears.

For `waylock`, use a service-specific PAM file and do not include `system-auth`.

See [[PAM Integration]].

### Waylock Still Uses System-Auth

Check:

```text
/etc/pam.d/waylock
```

Remove shared-stack includes when using the service-specific stack:

```pam
auth include system-auth
account include system-auth
password include system-auth
session include system-auth
```

Use the full service-specific `waylock` stack from [[PAM Integration]] instead.

### Waylock Remains on the Password Prompt After Failed Authentication

The recommended order is:

```text
password -> Howdy -> fprintd
```

Howdy does not need a prompt workaround in this flow:

```pam
auth       [success=4 default=ignore]  pam_unix.so          try_first_pass nullok
auth       [success=3 default=ignore]  pam_howdy.so
auth       [success=2 default=bad]     pam_fprintd.so       max-tries=1
auth       [default=die]               pam_faillock.so      authfail
```

When a PAM authentication token already exists, `pam_howdy.so` does not start native or input prompt
workarounds even if one was configured.

The final fingerprint rule uses `default=bad` so a complete password, Howdy, and fingerprint failure
continues into the real failure path.

### Fingerprint Fallback Causes Long Retry Delays

Reduce fingerprint retries:

```pam
auth       [success=2 default=bad]     pam_fprintd.so       max-tries=1
```

Or remove `pam_fprintd.so` from the affected service.

### PAM Workaround Behaves Incorrectly

Check the exact `workaround=` semantics and requirements in `pam_howdy(8)`:

```bash
man pam_howdy
```

If the selected mode uses input injection, verify access to `/dev/uinput`:

```bash
ls -l /dev/uinput
```

Then check the PAM log for setup or fallback failures:

```bash
journalctl -b -t pam_howdy --no-pager
```

### Nothing Happens After Enabling PAM

Check that PAM is using the edited service.

For the shared stack:

```text
/etc/pam.d/system-auth
```

For `waylock`:

```text
/etc/pam.d/waylock
```

Check logs:

```bash
journalctl -b -t pam_howdy --no-pager
journalctl -b --no-pager | grep -i howdy
```

</details>

<details>
<summary><h3>Polkit 127 issues</h3></summary>

Graphical polkit prompts may run `pam_howdy.so` inside the sandboxed
`polkit-agent-helper@.service`.

If command-line and normal PAM authentication work but graphical polkit authentication cannot access
the camera or `/dev/uinput`, inspect the service sandbox:

```bash
systemctl cat polkit-agent-helper@.service
```

A compatible drop-in may need to allow the required devices:

```ini
PrivateDevices=no
DeviceAllow=char-video4linux rw
DeviceAllow=/dev/uinput rw
```

Check logs:

```bash
journalctl -b --no-pager | grep -Ei 'howdy|pam_howdy|polkit-agent-helper|video|uinput|denied'
```

See [[Polkit 127 compatibility]] for setup details.

</details>

<details>
<summary><h3>Permission and path issues</h3></summary>

### Permission or Ownership Errors

Howdy rejects configuration and model paths that are unsafe for authentication.

For the normal Arch layout, check:

```bash
ls -ld /etc/howdy
ls -l /etc/howdy/config.ini
ls -ld /etc/howdy/models
ls -l /etc/howdy/models
ls -ld /usr/share/howdy/models
```

The usual permissions are:

```text
/etc/howdy                 root:root 0750
/etc/howdy/config.ini      root:root 0640
/etc/howdy/models          root:root 0750
/etc/howdy/models/*.dat    root:root 0600
```

Do not make these paths group-writable or world-writable to make authentication work.

If these files were manually changed, restore ownership and permissions with the package's expected
values before testing again.

### Symlink or Hardlink Is Rejected

Protected configuration and model files must be regular files in secure directories. If Howdy
reports a symlink or hardlink rejection, inspect the reported path:

```bash
ls -l PATH
stat PATH
```

Replace the affected file with a normal file in the expected directory. For downloaded face models,
rerun:

```bash
sudo howdy download-models
```

### Manual Edits Broke Configuration

Open the configuration through the CLI:

```bash
sudo howdy config
```

Fix the reported ownership, permission, or syntax problem instead of weakening filesystem
permissions.

</details>

<details>
<summary><h3>Config issues</h3></summary>

### Invalid Configuration Value

Open the configuration with:

```bash
sudo howdy config
```

For valid values, ranges, and defaults, use the installed configuration reference:

```bash
man howdy.ini
```

Then retest:

```bash
sudo howdy test
```

### Invalid Camera Path

`device_path` accepts the supported video-device paths shown by `howdy.ini(5)`. Prefer a stable
`/dev/v4l/by-id/*` or `/dev/v4l/by-path/*` path when available.

List them with:

```bash
ls -l /dev/v4l/by-id/
ls -l /dev/v4l/by-path/
```

Then update the configuration with `sudo howdy config`.

### Config File Is Rejected

Check the path and permissions:

```bash
ls -ld /etc/howdy
ls -l /etc/howdy/config.ini
```

If Howdy reports an ownership, symlink, hardlink, or writable-path error, use the **Permission and
path issues** section above.

</details>

<details>
<summary><h3>Suspend, lid, SSH, and session issues</h3></summary>

### Not Working After Suspend or Hibernate

Test after resume:

```bash
sudo howdy test
```

If authentication is being skipped because the system reports the lid as closed, check:

```ini
abort_if_lid_closed = true
```

For systems intentionally used with the lid closed, such as a docked laptop, set:

```ini
abort_if_lid_closed = false
```

Then test again:

```bash
sudo howdy test
```

### Disabled in SSH Sessions

Howdy Next skips facial authentication in SSH sessions when:

```ini
abort_if_ssh = true
```

Set it to `false` only if facial authentication should be attempted from SSH-triggered PAM flows:

```ini
abort_if_ssh = false
```

### Disabled When Lid Is Closed

Check:

```ini
abort_if_lid_closed = true
```

If using an external display or dock while the laptop lid is closed:

```ini
abort_if_lid_closed = false
```

</details>

<details>
<summary><h3>OpenCV issues</h3></summary>

### OpenCV Warning Messages

Test with OpenCV logging disabled:

```bash
OPENCV_LOG_LEVEL=0 sudo howdy test
```

If recognition still works, the warning may be diagnostic only. If capture or recognition fails,
use the surrounding Howdy error and the relevant camera or model section above.

### Models Fail to Initialize

Verify the installed models and retry:

```bash
sudo howdy download-models
sudo howdy test
```

</details>

<details>
<summary><h3>AUR and packaging issues</h3></summary>

### Checksum Mismatch on `howdy-next`

Caused by an outdated source tarball cached by the AUR helper after the repository migrated to GitHub.

Clear the helper cache and rebuild:

**yay:**

```bash
rm -rf ~/.cache/yay/howdy-next
yay -S howdy-next
```

**paru:**

```bash
rm -rf ~/.cache/paru/clone/howdy-next
paru -S howdy-next
```

### Stale VCS Clone or Exit Status 17 on `howdy-next-git`

```text
ERROR: ... is not a clone of https://github.com/nathawatc/howdy-next.git
makepkg context: exit status 17
```

The `makepkg` safety check fails because the cached clone still points to the old Codeberg remote. Remove the stale clone:

**yay:**

```bash
rm -rf ~/.cache/yay/howdy-next-git
yay -S howdy-next-git
```

**paru:**

```bash
rm -rf ~/.cache/paru/clone/howdy-next-git
paru -S howdy-next-git
```

</details>

## Advanced Tracing

Use `strace` only when the journal does not show enough information to identify a failure.

On Arch Linux, install it with:

```bash
sudo pacman -S strace
```

Trace a failing Howdy command and save the result:

```bash
sudo strace -f -s 200 -yy -o /tmp/howdy.trace howdy test
```

For file and permission failures, use a focused file trace:

```bash
sudo strace -f -s 200 -yy -e trace=%file -o /tmp/howdy-files.trace howdy test
```

For camera failures, focus on device access and V4L2-related calls:

```bash
sudo strace -f -s 200 -yy -o /tmp/howdy-camera.trace \
  -e trace=openat,close,ioctl,poll,ppoll,read,mmap,munmap howdy test
```

Search common kernel errors:

```bash
grep -E 'EACCES|EPERM|ENOENT|EBUSY|ENODEV|EINVAL|ELOOP|ENOTDIR' /tmp/howdy*.trace
```

If Howdy hangs, find the process and attach temporarily:

```bash
pgrep -af howdy
sudo strace -f -p PID
```

Stop the attached trace with `Ctrl+C`.

> [!WARNING]
>
> Trace files can contain usernames, paths, command arguments, environment data, descriptors, and
> authentication context. Review and redact traces before sharing them. Do not share enrolled face
> models or saved snapshots.

Remove temporary traces when finished:

```bash
rm -f /tmp/howdy.trace /tmp/howdy-files.trace /tmp/howdy-camera.trace
```

## Disable Temporarily

Disable Howdy Next PAM authentication without removing enrolled face models:

```bash
sudo howdy disable 1
```

Enable it again:

```bash
sudo howdy disable 0
```

If the command fails because the configuration is invalid, fix the reported configuration error first.

## See Also

- [[Home]]
- [[Configuration]]
- [[PAM Integration]]
- [[Polkit 127 compatibility]]
