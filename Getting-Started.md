# Getting Started

> [!NOTE]
>
> NixOS users should see [[NixOS]] for NixOS-specific setup.

Howdy Next is not a drop-in replacement for every legacy Howdy setup. If you are migrating from the
original Howdy, review the current configuration and PAM setup before enabling facial
authentication.

## Installation

### Arch Linux

Install the latest stable release from the AUR:

```bash
paru -S howdy-next
```

To follow the latest development version instead:

```bash
paru -S howdy-next-git
```

For normal system installation, prefer the packaged build instead of mixing a manual source install
with package-managed files.

## First-Time Setup

1. Download the required face-detection and recognition models:

```bash
sudo howdy download-models
```

2. Configure the camera and recognition settings:

```bash
sudo howdy config
```

Use a stable `/dev/v4l/by-id/*` or `/dev/v4l/by-path/*` camera path when possible.
See [[Configuration]] for the recommended tuning flow.

3. Add your face model:

```bash
sudo howdy add
```

To enroll another user:

```bash
sudo howdy -U username add
```

4. Test recognition before enabling PAM:

```bash
sudo howdy test
```

Do not continue to PAM integration until command-line recognition works reliably. If setup or
testing fails, see [[Troubleshooting]].

## Manage Face Models

List enrolled models:

```bash
sudo howdy list
```

For another user:

```bash
sudo howdy -U username list
```

Remove one model:

```bash
sudo howdy remove <index>
```

Remove all models for the selected user:

```bash
sudo howdy clear
```

## Enable PAM Integration

Howdy Next integrates with Linux authentication through PAM. The correct PAM rule depends on the
target service, such as `sudo`, a display manager, graphical authorization prompt, or lock screen.

See [[PAM Integration]] before changing PAM configuration.

Test a low-risk authentication path before relying on Howdy for login or a lock screen.

## Disable Howdy Temporarily

Disable facial authentication without removing enrolled models:

```bash
sudo howdy disable 1
```

Enable it again with:

```bash
sudo howdy disable 0
```

> [!WARNING]
>
> Facial recognition is weaker than password authentication. Keep password authentication
> available as a fallback and never use Howdy as the sole authentication method.
