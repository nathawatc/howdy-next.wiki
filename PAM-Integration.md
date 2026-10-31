> [!NOTE]
>
> NixOS users should see [[NixOS]] for NixOS-specific setup.

> [!WARNING]
>
> Incorrect PAM configuration can lock you out. Keep a root shell or another recovery path open
> while testing, and keep password authentication available.

Howdy Next integrates with Linux authentication through `pam_howdy.so`.

Before changing PAM, verify that recognition works:

```bash
sudo howdy test
sudo howdy list
```

Do not continue until command-line recognition works reliably.

## Workaround Option

`pam_howdy.so` supports a service-local `workaround=` option for password-prompt handling.
For the complete option reference and exact behavior, see `pam_howdy(8)`:

```bash
man pam_howdy
```

The examples below use `workaround=native` for TTY-backed services and
`workaround=native-input` where a graphical service needs an input fallback.

## Recommended Arch Setup

For normal Arch authentication flows, add Howdy to `/etc/pam.d/system-auth` so services that include
the shared stack can use it.

> [!IMPORTANT]
>
> PAM stacks vary between package versions and local configurations. Compare the example with your
> current `system-auth` and preserve the distribution-provided rules around it.

A typical authentication section with Howdy first, then password and fingerprint fallback is:

```pam
auth       required                    pam_faillock.so      preauth
-auth      [success=5 default=ignore]  pam_systemd_home.so
auth       [success=4 default=ignore]  pam_howdy.so         workaround=native
auth       [success=3 default=ignore]  pam_unix.so          try_first_pass nullok
auth       [success=2 default=bad]     pam_fprintd.so
auth       [default=die]               pam_faillock.so      authfail
auth       optional                    pam_permit.so
auth       required                    pam_env.so
auth       required                    pam_faillock.so      authsucc
```

Keep the existing `account`, `password`, and `session` sections from your distribution unchanged.

The numeric jump counts are specific to the surrounding stack. Do not copy a `[success=N ...]` rule
into a different PAM layout without adjusting it.

## Graphical Authentication Prompts

Graphical PAM consumers may not provide a usable terminal for `workaround=native`.
If Howdy should stop a concurrent graphical password prompt, use:

```pam
auth  sufficient  pam_howdy.so workaround=native-input
```

For polkit 127 and later, also see [[Polkit 127 compatibility]].

## Lock Screens

Some lock screens call PAM before or while collecting a password and can use the normal shared PAM
stack. Others collect a password before PAM starts.

`waylock` is a password-first example. For it, use a service-specific PAM file instead of including
`system-auth`.

### Waylock

Edit:

```text
/etc/pam.d/waylock
```

Use password first, then Howdy, then fingerprint fallback:

```pam
auth       required                    pam_faillock.so      preauth
-auth      [success=5 default=ignore]  pam_systemd_home.so
auth       [success=4 default=ignore]  pam_unix.so          try_first_pass nullok
auth       [success=3 default=ignore]  pam_howdy.so
auth       [success=2 default=bad]     pam_fprintd.so       max-tries=1
auth       [default=die]               pam_faillock.so      authfail
auth       optional                    pam_permit.so
auth       required                    pam_env.so
auth       required                    pam_faillock.so      authsucc
```

Keep the existing `account`, `password`, and `session` rules required by your system, but do not
include the shared `system-auth` authentication stack when using this service-specific order.

No workaround option is needed here because `waylock` has already collected the password before
Howdy runs.

If fingerprint fallback causes long delays after password and Howdy fail, reduce `max-tries` or
remove `pam_fprintd.so` from the `waylock` service.

## Test PAM Safely

After saving a PAM change, invalidate cached `sudo` credentials and test a low-risk command:

```bash
sudo -k
sudo true
```

Only after that works should you test graphical login, a lock screen, or another critical path.

If PAM authentication fails, see [[Troubleshooting]].

## Disable Howdy

Disable facial authentication without changing PAM files or removing enrolled models:

```bash
sudo howdy disable 1
```

Enable it again with:

```bash
sudo howdy disable 0
```

To remove Howdy from a PAM service entirely, remove its `pam_howdy.so` rule and test password
authentication again.

## Security

> [!WARNING]
>
> Facial recognition is weaker than password authentication. Keep password authentication
> available as a fallback and never use Howdy as the sole authentication method.
