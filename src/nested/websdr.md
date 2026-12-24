# WebSDR, KiwiSDR and RTL-SDR Receive

POTACAT can listen through a receiver other than your radio: a **KiwiSDR** or **WebSDR.org** station on the internet, or an **RTL-SDR** on your own network. It follows your radio's dial, so you can hear a signal from another location (handy when local noise covers it) while you transmit on your own rig. No radio license is needed just to listen.

## Add a receiver

Open **Settings > Station > WebSDR**. Each row has a **Label** (any short name) and a **Host** as `host:port`.

- Click **Browse…** to pick a station from POTACAT's built-in list (**Choose an SDR Station**), or type a host yourself. Port `8073` means a KiwiSDR; other ports are treated as WebSDR.org.
- **Add SDR** adds another row.
- The help text links to the live directories of [KiwiSDR](http://rx.linkfanel.net) and [WebSDR.org](http://websdr.org) receivers if you want one that isn't in the list.

## Listen through it

In the [VFO window](vfo-window.md), open its ⚙ settings and, under **WebSDR**, turn on **Enable WebSDR receive** and choose the station. **Add or edit SDRs** takes you back to the list above. While you listen through an SDR, the VFO window shows an **SDR RX** badge.

## KiwiSDR notes

- From POTACAT 1.14.5, a KiwiSDR served over HTTPS connects: use an `https://` address, or port 443. Before, it failed with "socket hang up".
- From POTACAT 1.13.8, KiwiSDR receivers on firmware 1.902 work again. Earlier versions went silent on them.
- Some KiwiSDR owners allow listening only on the receiver's own web page. POTACAT says so when you connect to one, instead of going quiet.

## An RTL-SDR on your network (rtl_tcp)

From POTACAT 1.13.8, the same list takes an **rtl_tcp** server: an RTL-SDR running `rtl_tcp`, or an SDRplay running `rsp_tcp`, on this PC or on another computer such as a Raspberry Pi by your antenna. Type it as `host:port`, for example `192.168.1.50:1234`. POTACAT recognises it when it connects and demodulates the signal itself: USB, LSB, CW, AM and FM.

- It sends about 4 Mbit/s, so use it on your own network, not over the internet.
- If the same SDR is your band scope (**Settings > Radio** > edit the radio > **Band scope from an SDR**), listening uses that connection and its gain and direct sampling settings.
- Tune outside your radio's range (NOAA weather, a 2 m repeater on an HF rig) and POTACAT tunes only the SDR and won't transmit; tune back into range and the radio is back.
- From 1.14.3, a tune from ECHOCAT does the same: when POTACAT can't move the radio (no CAT link, or the frequency is out of its range), it listens through an SDR that covers the frequency, and connects a listed SDR first if needed.

## With the radio off

From 1.14.9. With an SDR connected from the VFO window and the radio switched off or not answering, a spot click, the VFO dial or a typed frequency tunes the SDR, instead of saying the radio is not connected. An amber chip, **Radio off: SDR only**, says so, and nothing is sent to the radio. When the radio comes back, it keeps its own dial.

## SDRplay through SDRconnect

From 1.14.9, and not yet tried with a real receiver. An SDRplay receiver open in SDRplay's SDRconnect (nRSP-ST, RSP1B, RSPdx, RSPduo) can give a band scope, listening and FT8 receive.

1. In SDRconnect, turn on its own WebSocket server.
2. In **Settings > Radio**, edit the radio. Under **Band scope from an SDR**, tick **Show a band scope from a separate SDR (RTL-SDR, SDRplay) for this rig**.
3. Set **SDR type** to **SDRconnect (SDRplay nRSP-ST, or any SDRplay on SDRconnect)**.

POTACAT puts every SDRconnect setting it changed back when it lets go.

## FT8 from a WebSDR

From 1.14.2, JTCAT can decode from a WebSDR instead of the radio's sound card. See [Decode from a WebSDR](jtcat.md#decode-from-a-websdr).
