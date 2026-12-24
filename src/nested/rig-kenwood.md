# Kenwood TS-590, TS-890S, TS-2000 & TS-480

Kenwood rigs connect over **Serial CAT (Kenwood)** — the basic hookup (COM port, baud, Test Connection) is covered in [Serial CAT (Kenwood)](serial-cat-kenwood.md). This page covers the model-specific quirks.

## TS-590S / TS-590SG

### Connection

- Use the radio's **USB-B** port, not the ACC or COM connectors.
- The default baud rate is `9600`. To change it, use the radio's **USB port communication speed** menu: **68** on the TS-590SG, **62** on the TS-590S — and note you must **power-cycle the radio** for a baud change to take effect.
- If you get "no response from radio": match the baud on both sides, toggle **Disable DTR/RTS on connect** (USB adapters differ), and close every other program that could be holding the COM port.

### Rear (USB) audio: `TX;` vs `TX1;`

The 590 family selects its TX audio source with the keying command itself:

| Command | Keys the radio with |
|---|---|
| `TX;` | Front **mic** input |
| `TX1;` | **Rear/USB** audio input |

POTACAT keys the rear input for digital modes and remote audio. From 1.14.6 you choose the socket yourself: see [Transmit Audio Input](my-rigs.md#transmit-audio-input-kenwood). If your radio keys up but transmits silence on FT8, SSTV, or ECHOCAT voice, you're seeing the front-mic behavior — send `TX1;` as a custom CAT command to confirm: with `TX1;` the radio transmits the USB audio correctly.

> **Note:** The radio may still beep on each keying command — that's normal.

### ECHOCAT

With the radio in DATA mode, the PTT button disappears from ECHOCAT — that's by design (PTT is shown for SSB; in FreeDV modes, from 1.14.6, pressing PTT is refused with a message, because FreeDV transmit comes later). Take the radio out of data mode to get it back.

### Antenna tuner

From 1.14.6, the tune button starts the TS-590S/SG's tuner, including a remote tuner.

## TS-890S

When you PTT from your phone, the radio flips **USB → USB-D**. That's the **SSB-over-DATA** feature working as designed: it routes your phone's voice through the radio's USB audio input, mutes the shack mic, and restores the mode when you release PTT.

If you operate with the radio's own mic in hand, uncheck **SSB-over-DATA** in Settings (search for "SSB over Data") — otherwise the mode switch disables the very mic you're speaking into.

### Band scope

From 1.14.4, a TS-890S on its own USB or COM port at 115200 baud shows its band scope in **More > Band Scope**. POTACAT puts the radio's settings back when the scope closes. Below 115200 baud, POTACAT says which Baud Rate menu item to change. The scope does not work through Hamlib, and it has not yet been tried by an owner.

## TS-2000

- **Direct serial needs RTS/CTS** (POTACAT 1.13.2 and later sets it): like the TS-590, the TS-2000 only replies on a direct serial connection with RTS/CTS handshake. On older versions it connected but never answered.
- **No SWR over CAT**: the TS-2000 doesn't expose an SWR reading via CAT, so POTACAT's SWR bar stays dashed out. That's normal, not a fault.
- **Set the Radio Model to `TS-2000`**: with a generic or empty model selected, POTACAT polls commands the radio doesn't support, each one triggers the radio's `?;` error response — and the radio **beeps continuously**. Older Kenwoods (e.g. TS-850S) beep for the same reason; always pick the closest model.
- **SignaLink (or another interface) on ACC2:** when POTACAT keys a TS-2000 over CAT, the radio transmits its **front microphone**, not the audio on ACC2. Let the interface key the radio instead: in **Settings > Radio**, edit the rig and set **Transmit (PTT)** to **The audio interface keys it (SignaLink, the radio's VOX)**. CAT still tunes and changes mode. From 1.14.0 the same choice is on the **FLRig (a shared radio)** and **rigctld Network** connections. If you run the TS-2000 through flrig, there's no ALC reading.
- **Radio jumping into split when tuning?** Check POTACAT's **Enable Split Mode** setting first — when it's on, POTACAT deliberately sets up split on every QSY. This applies to all Kenwood-protocol rigs.

## TS-480

If the S-meter and power readings look far too low and SWR shows blank in ECHOCAT, update POTACAT — early builds converted TS-480 meter values with FlexRadio scaling by mistake.

From 1.14.5, POTACAT keys the TS-480 with data send, as it already did for the TS-590, TS-890 and TS-990, whether the radio is on a Kenwood serial link or through Hamlib. Before, it used the command for the front microphone, so FT8 over the ACC cable went out silent while the mic was live. 

That change left a TS-480 with an interface on the front microphone jack sending no audio. From 1.14.6, **Transmit audio input:** in **Settings > Radio** chooses **Rear (data / ACC2 socket)** or **Front (microphone jack)**, and a TS-480 asks you on its first transmit. See [Transmit Audio Input](my-rigs.md#transmit-audio-input-kenwood).

## Transmit power through Hamlib

From 1.14.0, a Kenwood connected through **Other Rig (Hamlib)** or **rigctld Network** keeps its transmit power when POTACAT connects. Hamlib's power reading on the TS-2000, TS-590S/SG and several others ends by setting the radio to its minimum, so these radios used to drop to 5 W at connect. POTACAT now reads and sets a Kenwood's power with the radio's own `PC` command.

From 1.14.0, a Kenwood that never answers on a serial port is tried with RTS/CTS flow control, as a Yaesu already was, and keeps the setting if the radio then answers. The **TS-890S** is a 100 W radio on the power slider, rig presets and Guest Pass caps.

## Other radios that speak Kenwood

The **FX4CR** (F5BUD firmware) presents itself to CAT software as a TS-590S — set it up exactly like a TS-590S over Serial CAT (Kenwood).
