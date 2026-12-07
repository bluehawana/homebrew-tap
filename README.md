# bluehawana/tap

Homebrew tap for my Mac apps. It currently provides one cask:

| Cask | Version | Requires |
|------|---------|----------|
| [`smartcharging`](Casks/smartcharging.rb) | 1.0.0 | macOS 14 Sonoma or later |

## Smart Charging

A menu bar app that shows what your charger is *actually* delivering. A "100 W"
charger with the wrong cable gives you 60 W, and macOS never mentions it — the
menu bar says *Charging* while the battery goes down.

```bash
brew install --cask bluehawana/tap/smartcharging
```

### About the trust prompt

Recent Homebrew asks you to trust any third-party tap before installing from
it. You will see a message about `brew trust` the first time. That is Homebrew
being careful about code from outside the official repositories, not a warning
about this cask specifically.

To trust this tap once:

```bash
brew trust bluehawana/tap
```

Everything here is open source — the [cask](Casks/smartcharging.rb) is under twenty
lines, and it downloads a Developer ID-signed disk image, notarised by Apple, from the releases of
[this repository](https://github.com/bluehawana/mac-smartcharging-monitor).
Read both before trusting either.

### Prefer not to use a tap?

Download the notarised `.dmg` directly from
[Releases](https://github.com/bluehawana/mac-smartcharging-monitor/releases)
and drag it to Applications. It opens without a Gatekeeper warning.

## Verifying what you installed

```bash
codesign -dv --verbose=2 /Applications/SmartCharging.app
spctl -a -vv /Applications/SmartCharging.app
```

You should see `source=Notarized Developer ID` and team `B5627M73YT`.
