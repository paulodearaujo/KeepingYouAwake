# KeepingYouAwake

KeepingYouAwake is a small menu bar utility for macOS *(Version 10.13 and newer)* that can prevent your Mac from entering sleep mode for a predefined duration or as long as it is activated.

https://keepingyouawake.app/

## Installation

**[Download the latest version here.](https://github.com/newmarcel/KeepingYouAwake/releases/latest)**

or install it via [cask](http://caskroom.github.io/): `brew install --cask keepingyouawake`.

<img src="./Extras/Screenshot@2x.jpg" width="500" />

## How does it work?

The app is a small wrapper around Apple's `caffeinate` command line utility. All current versions of macOS ship with this tool by default. You can read the manual page [here](https://web.archive.org/web/20140604153141/https://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man8/caffeinate.8.html).

### Does it work on a MacBook with a closed lid?

Not by default. `caffeinate` cannot keep a portable Mac awake with its lid closed, so out of the box KeepingYouAwake only prevents sleep on desktop Macs and portable Macs with an open lid. This fork adds an opt-in setting for it; see [Keep awake with the lid closed](#keep-awake-with-the-lid-closed).

## Keep awake with the lid closed

When *Settings › Advanced › Keep awake with the lid closed* is enabled, every activation also runs `sudo -n /usr/bin/pmset -a disablesleep 1`, which stops the Mac from sleeping when the lid closes. When the activation ends (manually, when its duration is over, on quit, or when the app crashes) it runs `sudo -n /usr/bin/pmset -a disablesleep 0` to allow sleep again.

`pmset` needs root, and the app never asks for your password. It relies on a sudoers rule that allows exactly these two commands and nothing else. Without the rule, the setting does nothing and the app logs an error.

### Install the sudoers rule

Run this once in Terminal. It writes the rule for your user, checks its syntax with `visudo` before installing it, and installs it owned by root with mode `440`:

```sh
f="$(mktemp)"
printf '%s ALL=(root) NOPASSWD: /usr/bin/pmset -a disablesleep 1, /usr/bin/pmset -a disablesleep 0\n' "$(whoami)" > "$f"
sudo visudo -cf "$f"
sudo install -o root -g wheel -m 440 "$f" /etc/sudoers.d/keepingyouawake-lid-closed
rm "$f"
```

Only run the `install` line if `visudo -cf` reports `parsed OK`; a broken file in `/etc/sudoers.d` can lock you out of `sudo`.

Check that the rule works without a password (this command allows sleep, so it is safe to run at any time):

```sh
sudo -k; sudo -n /usr/bin/pmset -a disablesleep 0 && echo "rule works"
```

Then enable *Keep awake with the lid closed* in *Settings › Advanced*. It applies from the next activation.

### Remove the sudoers rule

Turn the setting off, make sure sleep is allowed again, and delete the file:

```sh
sudo /usr/bin/pmset -a disablesleep 0
sudo rm /etc/sudoers.d/keepingyouawake-lid-closed
```

### Caveats

- **The flag is global.** `disablesleep` is a system-wide setting, not a per-process assertion like `caffeinate`. While an activation is running it affects the whole system, not just the lid, and other apps or users see sleep as disabled. Check the current value with `pmset -g | grep SleepDisabled`.
- **Heat.** A closed lid traps heat. A fanless MacBook Air throttles its CPU when it gets hot, so long, heavy workloads run slower with the lid closed. Do not leave it in a bag or on a soft surface.
- **Battery deactivation still applies.** If the battery threshold setting deactivates KeepingYouAwake, the activation ends and the Mac sleeps with the lid closed as usual.
- **Reboots are unverified.** Whether `disablesleep 1` survives a reboot or a forced power-off in the middle of an activation has not been tested. If the Mac refuses to sleep afterwards, run `sudo /usr/bin/pmset -a disablesleep 0`.

## Is this dangerous?

This utility will not harm your Mac because it is based on an official command line tool by Apple. **BUT** I cannot guarantee anything, so use this tool **AT YOUR OWN RISK**.

## Inspired by Caffeine

*KeepingYouAwake* is inspired by *[Caffeine](https://web.archive.org/web/20240625031548/https://www.lightheadsw.com/caffeine/)* from *Lighthead Software*. I used it for many years, but sadly it hasn't been updated in a while. Eventually in 2014 I decided to build a replacement for myself that was optimized for macOS Yosemite and used the [`caffeinate`](https://web.archive.org/web/20140604153141/https://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man8/caffeinate.8.html) command line tool under the hood.

## Still using old macOS versions?

- [Version 1.6.8](https://github.com/newmarcel/KeepingYouAwake/releases/tag/1.6.8) is the last release that supports macOS Big Sur and older (11.0, 10.15, 10.14, 10.13)
- [Version 1.6.2](https://github.com/newmarcel/KeepingYouAwake/releases/tag/1.6.2) is the last release that supports macOS Sierra (10.12)
- [Version 1.5.2](https://github.com/newmarcel/KeepingYouAwake/releases/tag/1.5.2) is the last release that supports macOS Yosemite (10.10) and El Capitan (10.11)

## Contribution Guidelines

If you plan to contribute to the project, I recommend taking a look at the [Contribution Guidelines](./CONTRIBUTING.md). These should cover common questions and will be updated over time.

## License

Everything in this project is licensed under the [MIT license](http://opensource.org/licenses/MIT). Provided image assets are also covered by this license.

*Although it's not required please do not redistribute forked versions of the app with the same name and icon. Thanks!*
