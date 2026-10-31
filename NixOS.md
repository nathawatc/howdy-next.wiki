Howdy Next includes a flake and NixOS module for installation and system integration.

> [!IMPORTANT]
>
> The module installs and prepares Howdy Next, but it does not enable `pam_howdy.so` for individual
> PAM services. Add only the PAM services you want to use.

## Add the Flake Input

Choose either a stable release or the development branch.

### Stable Release

Open the [Howdy Next Releases](https://codeberg.org/nathawat/howdy-next/releases) page and copy the
latest release tag, then use it as the Git ref:

```nix
howdy-next.url = "git+https://codeberg.org/nathawat/howdy-next?ref=refs/tags/<RELEASE_TAG>";
```

Nix does not automatically choose the newest versioned Git tag. To upgrade to a newer stable
release, change the tag and update the input.

### Development Branch

To follow the repository default branch instead:

```nix
howdy-next.url = "git+https://codeberg.org/nathawat/howdy-next";
```

With no explicit `ref`, the lock file pins the current repository `HEAD` until the input is updated.

### Complete Example

Add the selected input and import the module:

```nix
{
  inputs.howdy-next.url = "SELECTED_HOWDY_NEXT_URL";

  outputs = { self, nixpkgs, howdy-next, ... }@inputs: {
    nixosConfigurations.HOSTNAME = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";
      modules = [
        howdy-next.nixosModules.default
        ./configuration.nix
      ];
    };
  };
}
```

Replace `SELECTED_HOWDY_NEXT_URL`, `HOSTNAME`, and `system` with values for your system.
Howdy Next exports packages for `x86_64-linux` and `aarch64-linux`.

Update the lock file after adding or changing the input:

```bash
nix flake update howdy-next
```

## Enable Howdy Next

Enable the module:

```nix
{
  services.howdy-next.enable = true;
}
```

Rebuild:

```bash
sudo nixos-rebuild switch --flake .#HOSTNAME
```

## First-Time Setup

Download the required models:

```bash
sudo howdy download-models
```

Configure the camera and recognition settings:

```bash
sudo howdy config
```

Use a stable `/dev/v4l/by-id/*` or `/dev/v4l/by-path/*` camera path when possible. For the complete
configuration reference, use:

```bash
man howdy.ini
```

Add a face model:

```bash
sudo howdy add
```

Test recognition before enabling PAM:

```bash
sudo howdy test
```

Do not continue until command-line recognition works reliably.

## Configure PAM

NixOS generates `/etc/pam.d/*` declaratively. Configure Howdy through
`security.pam.services.<service>.rules.auth` instead of editing generated PAM files directly.

> [!WARNING]
>
> NixOS currently marks the `security.pam.services.<name>.rules` interface as experimental. Keep
> changes small, order new rules relative to existing rules, and keep a recovery path available.

`pam_howdy.so` prompt-workaround behavior is documented in `pam_howdy(8)`:

```bash
man pam_howdy
```

The examples below use `native` for TTY-backed services and `native-input` for graphical services
that need an input fallback.

### Sudo

Place Howdy before the normal Unix password rule:

```nix
{ config, ... }:

{
  security.pam.services.sudo.rules.auth.howdy = {
    order = config.security.pam.services.sudo.rules.auth.unix.order - 10;
    control = "sufficient";
    modulePath = "${config.services.howdy-next.package}/lib/security/pam_howdy.so";
    settings.workaround = "native";
  };
}
```

### Graphical Polkit Prompts

For graphical polkit prompts that need an input fallback:

```nix
{ config, ... }:

{
  security.pam.services."polkit-1".rules.auth.howdy = {
    order = config.security.pam.services."polkit-1".rules.auth.unix.order - 10;
    control = "sufficient";
    modulePath = "${config.services.howdy-next.package}/lib/security/pam_howdy.so";
    settings.workaround = "native-input";
  };
}
```

The NixOS module applies the required polkit device-access compatibility when polkit is enabled.

### Other PAM Services

For display managers, lock screens, or other PAM consumers, configure only the corresponding
`security.pam.services.<service>` entry.

Lock screens such as `waylock` that collect a password before invoking PAM require a password-first
order rather than the Howdy-first order shown for `sudo`.

For more detail on authentication ordering and workaround behavior, see [[PAM Integration]].

## Test PAM Safely

Rebuild after changing PAM configuration:

```bash
sudo nixos-rebuild switch --flake .#HOSTNAME
```

For `sudo`, invalidate cached credentials and test a low-risk command:

```bash
sudo -k
sudo true
```

For graphical polkit authentication:

```bash
pkexec true
```

Do not test a display-manager login or lock screen first. Keep a root shell or another recovery path
available while changing PAM configuration.

## Disable Authentication

Disable Howdy without removing enrolled models:

```bash
sudo howdy disable 1
```

Enable it again with:

```bash
sudo howdy disable 0
```

To remove Howdy from a PAM service, remove its `rules.auth.howdy` declaration and rebuild NixOS.

## Troubleshooting

Start by testing outside PAM:

```bash
sudo howdy test
```

For PAM failures, inspect the generated service and journal:

```bash
cat /etc/pam.d/<service>
journalctl -b -t pam_howdy --no-pager
```

See [[Troubleshooting]] for camera, recognition, permission, PAM, and advanced tracing diagnostics.

## Update Howdy Next

For a stable installation, check the
[Howdy Next Releases](https://codeberg.org/nathawat/howdy-next/releases) page and replace the tag in
`howdy-next.url` when a newer release is available.

For the development input, updating moves the lock file to the current repository `HEAD`.

After either change:

```bash
nix flake update howdy-next
sudo nixos-rebuild switch --flake .#HOSTNAME
```

## Security

> [!WARNING]
>
> Facial recognition is weaker than password authentication. Keep password authentication
> available as a fallback and never use Howdy as the sole authentication method.
