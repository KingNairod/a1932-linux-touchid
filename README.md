# Touch ID on Linux for the MacBook Air A1932 (old bridgeOS)

Working Touch ID on Linux for the 2018/2019 MacBook Air (A1932, MacBookAir8,1 / 8,2)
**when the T2 chip still runs an old bridgeOS** (here: bridgeOS `17P2551`, the one that
ships with macOS 10.14 Mojave), plus a fast macOS-like lock screen:
lock, then touch Touch ID or type your password, and you're back in about a second.

This builds on the excellent [KaiT2en](https://github.com/kaiT2en/KaiT2en-Fedora) `t2-touchid`
bridge (fprintd ↔ T2 BiometricKit). It is a set of patches and configs **based on** that work.
It is **not** KaiT2en and is not affiliated with or endorsed by that project.

Reported upstream: [kaiT2en/KaiT2en-Fedora#150](https://github.com/kaiT2en/KaiT2en-Fedora/issues/150).

> Tested on: MacBookAir8,2 (A1932), bridgeOS 17P2551, Linux Mint 22.3 XFCE (Ubuntu 24.04 base),
> t2 kernel, KaiT2en `t2-touchid` 0.1.0-3, fprintd 1.94.3, libfprint 1.94.7.


<sub>Search terms: MacBook Air 2018 / 2019 Touch ID Linux, A1932 fingerprint Linux, MacBookAir8,1, MacBookAir8,2, T2 Touch ID Ubuntu / Linux Mint / Fedora, fprintd T2, t2-touchid not working, "cannot reach the sensor: BiometricKit status 0xffffffff", bridgeOS 17P2551, Mojave T2 firmware Touch ID Linux.</sub>

---

## The symptom

`t2-touchid` installs, the T2 network link (`t2_ncm`) is up, but the service log only shows

```
cannot reach the sensor: BiometricKit status 0xffffffff
```

and no fingers ever get bound. Restarts, forcing the macOS uid, re-enrolling in macOS: nothing helps.

## What is actually going on

We captured the BridgeXPC traffic between Linux and the T2 and probed BiometricKit by hand.
Findings on bridgeOS 17P2551:

1. **`0xffffffff` is not the real error.** The daemon prints negative SEP status codes as
   `u64::MAX`. The real reply is `0xE00002C2` (`kIOReturnBadArgument`).
2. **The T2 rejects the `READINESS` command (0x53)**, which old bridgeOS does not support.
   The daemon treats that as fatal.
3. **Sending `LOAD_CALIBRATION` (0x20) makes the old T2 drop the connection.** On this
   bridgeOS the sensor is already calibrated by `bkremoted`. Skipping both commands works.
4. **The fingers only show up after a macOS password login since the T2 last powered on.**
   Before that the Secure Enclave reports 0 enrolled fingers. Doing a macOS **Restart**
   (not Shut Down) into Linux keeps the T2 unlocked.
5. **The match result says *which* user matched.** Bytes 16..20 of the match event hold the
   matched macOS uid (LE), bytes 20..36 the identity UUID (`0xffffffff` = no match). The SEP
   identifies against **every** macOS account's fingers, not only the ones you sent. If you
   enrolled fingers under two macOS accounts, half your touches "fail" with a daemon that only
   knows one uid.
6. **fprintd 1.94.3 on Ubuntu 24.04 only verifies the *first* stored print for "any finger"**
   on this virtual device, so with several bound fingers only one of them could ever log in.

Fingerprints never leave the Secure Enclave. Matching is done by the T2 itself, and Linux
only gets "this enrolled finger matched".

## What the patch changes

`patches/t2-touchid-a1932-legacy-bridgeos.patch` (against KaiT2en-Fedora, `t2-services/t2-touchid`):

| Change | Why |
|---|---|
| If `READINESS` returns `kIOReturnBadArgument`, skip readiness **and** `LOAD_CALIBRATION` | Old bridgeOS. Newer bridgeOS keeps the original path unchanged |
| Print the real signed SEP status | No more misleading `0xffffffff` |
| Parse the matched uid + UUID at offset 16 of the match result | Exact, and a no-match is explicit |
| `T2_TOUCHID_EXTRA_UIDS` | Accept fingers from more than one macOS account |
| `T2_TOUCHID_SINGLE_PRINT=1` | Expose all fingers to fprintd as one print (works around fprintd 1.94.x) |
| `T2_TOUCHID_WAKE_ON_TOUCH=1`, `T2_TOUCHID_WAKE_KEY` | While the session is locked, a touch on Touch ID taps a key on a private uinput keyboard so the lock screen wakes. It never unlocks anything itself; the normal PAM/fprintd match decides |
| Status file `/run/t2-touchid-state/status` | `ok` / `needs_macos_login` / `unreachable`, for warnings (see below) |
| `T2_TOUCHID_DEBUG=1` | Dumps unrecognised match results to the journal |

All new behaviour is opt-in through `/etc/kait2en/t2-touchid.conf` (see `config/t2-touchid.conf.additions`).

## Install

> You need KaiT2en's `t2-touchid` and `t2-ncm` installed and the T2 link working first
> (follow their docs). Keep backups of every file you replace. A broken PAM file can lock
> you out: keep a root terminal or a TTY (Ctrl+Alt+F3) open while testing.

### 1. Build the patched daemon

```sh
# KaiT2en-Fedora source matching your installed t2-touchid version
cd KaiT2en-Fedora
patch -p1 < /path/to/a1932-linux-touchid/patches/t2-touchid-a1932-legacy-bridgeos.patch

# The code is Rust edition 2024. Ubuntu 24.04's default rustc (1.75) is too old:
sudo apt install rustc-1.89 cargo-1.89 libinput-dev libudev-dev pkg-config
# libudev-sys's build script calls plain `rustc`, so put versioned shims first in PATH:
mkdir -p ~/rustbin && ln -sf /usr/bin/rustc-1.89 ~/rustbin/rustc && ln -sf /usr/bin/cargo-1.89 ~/rustbin/cargo
cd t2-services/t2-touchid && PATH=~/rustbin:$PATH cargo build --release --locked
```

### 2. Install it

```sh
sudo cp -a /usr/bin/t2-touchid /usr/bin/t2-touchid.orig          # backup
sudo install -m 0755 target/release/t2-touchid /usr/bin/t2-touchid
# add the options you want from config/t2-touchid.conf.additions:
sudoedit /etc/kait2en/t2-touchid.conf
# status file directory:
sudo mkdir -p /etc/systemd/system/kait2en-t2-touchid.service.d
sudo cp config/systemd/status.conf /etc/systemd/system/kait2en-t2-touchid.service.d/
sudo systemctl daemon-reload && sudo systemctl restart kait2en-t2-touchid
journalctl -u kait2en-t2-touchid -b | tail
```

You want to see:

```
t2-biometrickit: READINESS unsupported (legacy bridgeOS); skipping readiness check and calibration load
t2-touchid: BiometricKit session open
t2-touchid: macOS uid 501 has 3 enrolled finger(s)
```

If it says 0 fingers: boot macOS, log in **with the password**, then Apple menu → **Restart** into Linux.

If you change `T2_TOUCHID_SINGLE_PRINT` after fingers were already bound, clear them first:
`fprintd-delete $USER` then restart the service, which re-binds them.

Test: `fprintd-verify`, then touch the sensor → `verify-match`.

### 3. Fingerprint for sudo / login

On Linux Mint: `sudo pam-auth-update --enable fingwit` (or the `fprintd` profile elsewhere).
Mint's fingwit keeps the **boot** login password-only, so the keyring still unlocks. sudo,
polkit and the lock screen take the finger, with password fallback after the timeout.

### 4. Fast lock screen (XFCE): password **or** finger, no black screen, no clicking

The default light-locker → slick-greeter path makes you click "Log In" after a fingerprint.
This setup uses xfce4-screensaver instead:

```sh
sudo apt install xfce4-screensaver
# stop light-locker from autostarting
printf '[Desktop Entry]\nType=Application\nName=Screen Locker\nExec=light-locker\nHidden=true\n' > ~/.config/autostart/light-locker.desktop
pkill -x light-locker; xfce4-screensaver &

# scripts
install -m 0755 scripts/lock-now scripts/lock-hint scripts/touchid-notify ~/.local/bin/
sudo install -m 0755 scripts/touchid-status /usr/local/bin/
cp config/autostart/*.desktop ~/.config/autostart/

# lock screen PAM: password first, Touch ID via the daemon's Enter tap
sudo cp -a /etc/pam.d/xfce4-screensaver /etc/pam.d/xfce4-screensaver.bak
sudo cp config/pam.d/xfce4-screensaver /etc/pam.d/xfce4-screensaver

# point your lock shortcut at lock-now (shows the unlock prompt immediately)
xfconf-query -c xfce4-keyboard-shortcuts -p '/commands/custom/<Primary><Alt>l' -s "$HOME/.local/bin/lock-now"
```

How it behaves:

- **Lock** (`lock-now`): locks, and the unlock prompt appears right away.
- **Type your password**: it's checked first (`pam_unix nodelay`), so it unlocks instantly.
- **Touch Touch ID**: the daemon sees the finger and taps Enter. The empty password fails
  instantly, `pam_fprintd` takes over and the finger, still on the sensor, is verified.
  You're in after about a second.
- **Screen already dark**: the touch wakes it. A second touch may be needed.
- A mistyped password waits up to 10 s for a finger before "incorrect".

`lock-hint` is needed because xfce4-screensaver does not set logind's `LockedHint`. It mirrors
the screensaver's `ActiveChanged` signal into logind, and the daemon uses that to know when
to watch for a wake touch.

> We also tried `pam-fprint-grosshack` (password and finger in parallel inside PAM). With
> xfce4-screensaver the dialog hung after a successful finger match, so don't use it here.

### 5. "Is Touch ID on?" warnings

```sh
touchid-status          # human readable, exit 0 ready / 1 needs macOS login / 2 off
touchid-status --short  # ready | needs-macos-login | unreachable | service-off
```

- `touchid-notify` (autostart) shows a desktop notification after login and on every change.
- Add `config/pam.d/lightdm.snippet` above `@include common-auth` in `/etc/pam.d/lightdm`, and
  above the first `auth` line of the lock screen PAM file. When Touch ID isn't ready, the
  prompt then says *"Touch ID OFF: boot macOS, log in with your password, then Apple menu >
  Restart into Linux."*

## Known limits

- **Cold boot / dead battery / Shut Down**: Touch ID stays off until a macOS password login
  plus Restart. That's how the Secure Enclave works on this bridgeOS, and it can't be fixed
  from Linux.
- Suspend can sometimes break it until the next macOS login.
- You **cannot enroll fingers from Linux**. Enroll them in macOS.
- A `t2-touchid` package update overwrites the patched binary. Re-apply and rebuild.
- With `T2_TOUCHID_EXTRA_UIDS`, anyone enrolled under those macOS accounts can unlock your
  Linux account. Only list accounts whose fingers are yours.

## License

GPL-3.0-or-later (see `LICENSE`), like the KaiT2en `t2-touchid` code the patch modifies.
"KaiT2en" is the name of the upstream project and is used here only to say what this is based on.
