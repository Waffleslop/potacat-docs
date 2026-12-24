# Frequently Asked Questions

The questions that come up most often, with settled answers. If you don't find yours here, try the search box at the top of the page — and if the docs still let you down, ask in the Discord. To report something broken, see [Report a Bug](community--support.md#report-a-bug).

## Apps and pricing

#### What's the difference between POTACAT, ECHOCAT, JTCAT, and CWCAT?

They're a family, and most of them live inside one app:

- **POTACAT** is the desktop app — a free, open-source hunter/activator tool for POTA, SOTA, and DX. It connects to your radio via CAT, shows live spots, one-click tunes, and logs your contacts.
- **ECHOCAT** is the remote control for POTACAT. It's a server built into the desktop app — there's nothing separate to install on the shack computer. You connect from a phone or tablet, either in a browser (ECHOCAT Web) or with the native iOS/Android apps. See [ECHOCAT Connectivity](nested/echocat-connectivity.md).
- **JTCAT** is the FT8/FT4 engine built into POTACAT. It decodes and transmits digital modes natively — you don't need WSJT-X — and it works remotely through ECHOCAT too.
- **CWCAT** is a separate app: a CW skimmer for FlexRadio.

#### Is there a phone app?

Yes. **ECHOCAT** has native apps on the Apple App Store and Google Play for a one-time $9.99 purchase — a single lifetime fee that includes all updates. If you'd rather not pay, **ECHOCAT Web** (the browser version) stays free.

Mostly, the app is a remote control: you run POTACAT on a Windows, Mac, or Linux computer connected to the radio, and the phone connects to it. For the ways to connect — same Wi-Fi, Tailscale, or POTACAT Cloud — see [ECHOCAT Connectivity](nested/echocat-connectivity.md).

The mobile app's **ACT** tab also works on its own in the field, with no desktop running: start an activation and log QSOs on the phone. See [Activating without a desktop](echocat.md#activating-without-a-desktop).

#### Is POTACAT really free? What costs money?

POTACAT desktop and ECHOCAT Web are free and open source, and always will be. Two things are paid:

- **ECHOCAT mobile apps** (iOS/Android): $9.99, one time.
- **POTACAT Cloud**: an optional subscription at $5/month or $50/year, with a free trial when you activate it inside POTACAT. Cloud adds conveniences like cloud log backup and multi-device logging, a tunnel that connects your phone to your shack without a VPN, and rig sharing with other operators.

#### I made my Cloud account with Sign in with Apple. How do I sign in on the desktop?

From 1.13.2, **Settings > Cloud** takes **Email or callsign**. Accounts made with Sign in with Apple and Hide My Email don't have an address you know, so sign in with your callsign and the account's password.

#### I pressed Upload and POTACAT says Cloud already has my contacts. What should I do?

From 1.14.9, if POTACAT Cloud already holds contacts for your account, **Upload** says how many and asks before sending. If this computer's log is a separate copy of the same contacts, uploading stores each one twice. Upload from one computer only; the others get the contacts through sync. **Upload anyway** goes ahead, **Cancel** stops.

#### Can Cloud sync delete contacts from my Cloud logbook?

Not by itself. From 1.14.8, a sync never deletes a contact from the Cloud; removing a real duplicate is yours to do with **Find Duplicates**. If more than 25 deletions would reach your Cloud logbook within an hour, or any deletion of a contact that belongs to another operator profile on this computer, POTACAT holds them and asks: **Keep in Cloud**, or **Delete N from Cloud**. From 1.14.9, when Cloud holds back deletions from this computer, **Settings > Cloud** says how many it kept; **Review** lists them. Your local log is not touched either way.

#### How do I delete my POTACAT Cloud account?

From 1.14.9, **Delete account** is a link in **Settings > Cloud**. It emails you a link to delete your POTACAT Cloud account and its Cloud logbook copy. The log on this computer is not touched.

#### Which platforms does the desktop app support?

Windows 10 and later, macOS 12 (Monterey) and later, and Linux (including arm64), with installers for all three at [potacat.com](https://potacat.com). On a Raspberry Pi, use a Pi 4 or 5 with 64-bit Raspberry Pi OS and the `arm64` files; see [Installation: Linux](nested/installation.md#linux). Chromebooks are not a supported platform.

## Features you might have missed

#### Can POTACAT send Winlink email?

Yes, from 1.13.1. Open **More ▾ > Winlink Mail**. It works over the internet on Windows, Linux and Mac, and over the radio with ARDOP and packet, with nothing else to install. As of 1.14.5, on a Mac neither has been confirmed with a gateway yet. See [Winlink Email](nested/winlink.md).

#### Can N1MM+ control my radio through POTACAT?

Yes, from 1.13.1. Turn on **Settings > Tuning > Let N1MM+ (or another logger) control the radio**, then point N1MM+ at POTACAT as a Kenwood TS-2000 over TCP. It works even when this PC is driving a remote shack. See [Let N1MM+ control the radio](radio-setup.md#let-n1mm-or-another-logger-control-the-radio).

#### Can I look up my previous QSOs with a callsign?

Yes. Press `Ctrl+L` and type the callsign — the logger shows your past QSOs with that station, whether or not they're currently spotted. The pop-out logger has a Past QSOs panel that does the same thing.

#### Do I need to respot an activator after I work them?

No. When you log a POTA QSO with `Ctrl+L`, the activator is respotted automatically (you can turn this off in the log dialog). `Ctrl+R` respots the selected spot without logging anything.

#### How do I get operator names to show on spots?

Enter your QRZ credentials at **Settings > Station**, under **QRZ.com Callsign Lookup**. A regular QRZ account is all you need — name lookup does not require a paid QRZ subscription.

#### Can I sort the spot table by more than one column?

Yes — click a column header to sort, then `Shift`+click a second column for a secondary sort.

#### The text is too small (or too big).

Use `Ctrl` `+` to zoom in, `Ctrl` `-` to zoom out, and `Ctrl` `0` to reset.

#### Where do I report a bug?

In POTACAT: open **Settings** and click **🐞 Report a Bug** at the bottom of the tab list on the left. It records a log while you reproduce the problem and builds a report to paste in the Discord **#bug-report** channel. The small **Report Bug** link at the bottom of the main window opens GitHub issues instead. See [Report a Bug](community--support.md#report-a-bug).

#### Can POTACAT run alongside Win4Yaesu, Log4OM or another CAT program?

Yes. Only one program can hold the radio's COM port, so give POTACAT a virtual COM port (Win4Yaesu can make one), or share through flrig or rigctld. POTACAT doesn't use OmniRig and needs no OmniRig changes. "Access denied" means another program holds the port POTACAT tried to open. See [Sharing Your Radio with Other Programs](nested/sharing-your-radio.md).

#### What's the difference between TX Pwr, Drive and ALC?

**TX Pwr** is the radio's RF power setting. **Drive** is how loud POTACAT's audio is going into the radio, together with the radio's own USB input level (USB MOD Level on an Icom, DT GAIN on an FT-991A, RPORT GAIN on an FTDX10 or FTDX101). **ALC** shows when that audio is more than the transmitter needs. Set Drive so the radio reaches TX Pwr with little or no ALC. See [Transmit Level](nested/jtcat.md#transmit-level-tx-pwr-drive-and-alc).

#### Where's the list of keyboard shortcuts?

Press `F1` for the full hotkey list, or see [Keyboard Shortcuts](keyboard-shortcuts.md).

#### Can I send my own CAT commands to the radio?

Yes. Click the **Rig** button at the top of the Table view and open the **Custom** tab to create your own CAT command buttons — notch filter, split, anything your radio's protocol supports. The buttons you define also appear in ECHOCAT, so they work from your phone too. If CAT control itself is misbehaving, see [CAT Control Issues](nested/cat-control-issues.md).

From 1.14.2, a custom toggle can show the radio's real state. Give it a **Read** command and an **ON when** rule (for example `IF;` and `33=1` for split on a TS-480). POTACAT reads it at connect, after each press and when the panel opens, never while transmitting. A toggle with nothing to read shows **?**.

#### Is there an equalizer for receive audio?

No. POTACAT has no receive EQ. The EQ it has is for **transmit**: **TX EQ + Compression** in **Settings > ECHOCAT** shapes your microphone audio from ECHOCAT, and the VFO window's **Transmit audio** panel has a transmit **EQ** too (presets Ragchew, Pileup, DX and Custom). To shape what you hear, use the radio's own filters and DSP (the **Rig** controls in POTACAT reach many of them), or [AI noise reduction](nested/ai-noise-reduction-rm-noise.md).

#### Can I listen through a WebSDR or KiwiSDR?

Yes. Add the receiver in **Settings > Station > WebSDR**, then turn on **Enable WebSDR receive** in the VFO window's settings. POTACAT follows your radio's dial on the SDR while you transmit on your own rig. An RTL-SDR on your network works too. See [WebSDR, KiwiSDR and RTL-SDR Receive](nested/websdr.md).

#### Can I send my own FT8 message?

Yes. In the JTCAT window, click the TX message readout and type a standard message or up to 13 characters of free text, then press Enter. See [Send your own message](nested/jtcat.md#send-your-own-message).

#### How do I drop to 60 W automatically for FT8?

Use a rig profile (POTACAT 1.13.0 and later). Open **Settings > Profiles** (or **Rig > Presets**), make a profile named `FT8` with TX power 60 (and AF gain 0 if you want the speaker quiet), and assign it to **Digital** under "Apply by itself when the mode changes to". Make a second profile for SSB at your usual power. The radio then switches levels by itself whenever the mode changes, including when an FT8 session starts. See [Rig Profiles](radio-setup.md#rig-profiles).

#### Can I run my shack from a laptop running POTACAT?

Yes, from 1.13.0. Pair the laptop with the shack PC under **More ▾ > Remote Radios…** and it drives the radio like the phone app does: VFO, HOLD TO TALK, FT8, JS8, SSTV, CW and voice macros. See [Run Your Shack from Another POTACAT](nested/remote-desktop.md).

#### Can I run POTACAT headless on a Raspberry Pi and use it from a browser?

Yes, with a desktop still running on the Pi. Starting POTACAT with `--headless` runs the full app with its window hidden, so CAT, spots, FT8, the CW keyer and ECHOCAT all work, and you operate from ECHOCAT Web in a browser or the ECHOCAT app. It is not a server mode: the Pi must boot to its desktop, and the first setup (callsign, radio, pairing your phone) needs a monitor or remote desktop. See [Running Headless](nested/headless.md), which is still a draft.

With no window there is no **Report a Bug** button. To send us a log, see [Getting a log without the window](nested/installation-issues.md#getting-a-log-without-the-window-headless--raspberry-pi), and [Report a Bug](community--support.md#report-a-bug) for where to post it.

#### Can I hide a spot I don't want to see?

Right-click it. You can hide the spot for 1 hour, 2 hours, 1 UTC day, or forever. Hiding applies to that callsign and frequency — not to every spot from that call — and there's a hidden-spots list where you can review and undo your choices.

#### Can I watch for a callsign only on certain bands or modes?

Yes. Watchlist entries accept a `CALLSIGN:BAND:MODE` syntax: `W1AW` matches everywhere, `K4SWL:20m` only on 20 meters, `KI6NAZ:CW` only on CW, and `W1AW:40m:SSB` only on 40 meter SSB. See [Watchlist](nested/watchlist.md).

#### How do I log a multi-operator activation, or a station at more than one park?

Commas. Enter multiple callsigns comma-separated in the call field to get one log entry per operator (pass-the-mic style), and enter multiple park references comma-separated in the reference field for n-fer contacts. See [Multi-Park Activations](nested/multi-park-activations.md).

#### Is there a way to test activating without a real park?

Yes — use the `K-TEST` park reference, a practice park for testing your activation setup. When you're done, QRT your spot on the POTA spot page so hunters don't chase it.

## How POTACAT behaves (and why)

#### What do the checkmarks next to callsigns mean?

A green ✅ means the station is in your log — you've worked them before at some point. A grey checkmark means you've already worked them on the current UTC day on that band, which is why the spot is muted. A **dim** checkmark (1.13.1 and later) means you haven't worked the station on this band and mode, but did work them today on another one. Hover it to see which. The spot is a new contact. See [Hunter Mode](hunter-mode.md) for the full spot-table legend.

#### What does the yellow star mean?

That callsign is on your [watchlist](nested/watchlist.md).

#### I skipped a station and it came back after a restart. Why?

That's how Skip works: it's per-frequency, kept in memory only, and resets when the app restarts. It's designed for Scan mode — it also won't follow an activator who moves to a new frequency. If you want a spot gone for longer, use right-click hide instead.

#### My iPhone pairs at home but won't connect over Tailscale. My shack runs Linux.

On Linux, Tailscale gives certificates only to its operator user, so POTACAT can't get the Tailscale certificate the ECHOCAT app needs away from home. The tell is that ECHOCAT Web in a browser opens at the Tailscale address (after a certificate warning) but the app won't connect there. Run this once on the shack PC:

```
sudo tailscale set --operator=$USER
```

Then restart POTACAT and scan a new pairing QR once on your home network. See [Connectivity & Pairing](nested/echocat-connectivity.md#linux-only-let-potacat-ask-for-the-certificate).

#### When does a worked activator show up again?

A worked station stays hidden until the next UTC day, or sooner if the activator moves to a new park.

#### Why don't I have a Log button?

Logging is always on, and there is no setting to enable it. The **Log** button and the Logbook are always there. The choice you make is whether your log syncs to POTACAT Cloud, on the **Cloud** tab in Settings.

#### A band I use has disappeared since 1.13.3. Where did it go?

From 1.13.3, POTACAT shows only the bands your radio's model covers. If you reach a band the standard model doesn't list (4 m on a European radio, or a transverter band), tick it in **Settings > Radio** under **Check all bands you can use with this radio**. See [Your Radio's Bands](nested/my-rigs.md#your-radios-bands).

#### Some old contacts were logged at a frequency like 14.074 kHz. Can POTACAT fix them?

From 1.13.3 it does so by itself. At the first start, POTACAT repairs contacts saved with MHz typed into the kHz box, and keeps a backup of the log beside it (a `.pre-freq-repair-….bak` file) before changing anything. The repaired records sync to POTACAT Cloud. New entries are read correctly whether you type MHz, kHz or Hz; a frequency in no amateur band is logged blank rather than wrong.

#### Can I change where my log file is stored?

You can, but be careful: changing the ADIF log path starts a **new, empty log** at the new location. Your old file isn't deleted — it stays where it was — but POTACAT won't move it for you, and new QSOs land in the new file.

#### How does POTACAT know which parks I've already hunted?

From your POTA account: download your hunted-parks CSV from pota.app (under My Stats) and import it in **Settings > Spots**. Parks in your POTACAT log count too, with no CSV. That's what powers the NEW-park badges and the Hide Worked Parks filter. See [Hide Worked Parks](nested/hide-worked-parks.md) and [Parks Worked](nested/parks-worked.md).

#### I tapped an FT8 callsign and nothing transmitted until the next cycle. Is that a bug?

No — it's timing physics. An FT8 transmission needs about 12.5 seconds of the 15-second window, so there's roughly a 2-second grace window at the start of each cycle. Tap within it and POTACAT transmits immediately; miss it and you wait for the next cycle, exactly as WSJT-X would.

#### Why don't JTCAT's dB numbers match WSJT-X?

They aren't SNR. JTCAT's per-decode figures are its own decoder confidence scores, not calibrated signal-to-noise readings, so they won't line up with WSJT-X's dB values.

## Features that were declined (and why)

#### Will POTACAT add leaderboards, profiles, or social features?

No — POTACAT is staying in its lane as a hunting and activating tool, not a social platform. Related privacy note: your QSO logs are never exposed to anyone; cloud-stored logs are only reachable through widgets you choose to embed yourself.

#### Can the mobile app do FT8 directly to a radio (via a digirig) without a computer?

No, and it's not on the roadmap — other apps already serve that use case well. ECHOCAT mobile does run FT8, but through your POTACAT desktop.

#### Why is there no "delete all" button in the logbook?

It's deliberate, to protect you from wiping a log by accident. The log is a plain ADIF file (its location is shown in Settings), so if you truly want a fresh start, rename the file or clear its contents outside POTACAT.

#### Does POTACAT upload to LoTW?

Yes. POTACAT signs and uploads your log through your own TrustedQSL (TQSL) install, so you need TQSL set up with your callsign certificate and a Station Location. Turn it on in **Settings > Logging** and press **Upload to LoTW**. Each activation is signed with the grid and state of its park, not your home location. The same section downloads your LoTW confirmations back into the log. See [LoTW Upload](nested/lotw-upload.md).
