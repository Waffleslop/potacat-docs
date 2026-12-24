# SSTV

POTACAT receives and sends slow-scan TV pictures with nothing else to install. Open **More ▾ > SSTV**.

- **Receive:** pick a calling frequency with the frequency button at the top left, or type another frequency in kHz and press Enter. Pictures appear as they arrive and are saved to the **Received** tab. A picture from a weak signal is shown but not saved automatically; press **Keep** to save it. **Fix slant** and **Redecode** straighten a slanted picture.
- **Send:** build a picture in the compose area (**Photo…** for a background, **+ Text** for text, or a template from the **Templates** tab), then press **TRANSMIT**. Double-click a received picture, or press **↩ Reply**, to answer it.
- **How SSTV contacts work**, under the ⚙ gear, explains the usual exchange.

SSTV also works from ECHOCAT and from [another POTACAT](remote-desktop.md#sstv). In the ECHOCAT app, the template browser has a **From desktop** section with the templates saved on your computer. They're read-only on the phone, and their text uses the phone's fonts.

## Text styles

From 1.14.3, each text line on a picture has its own style:

- **Typeface**
- **Outline (O)**, which keeps the words readable after transmission
- **Shadow (S)**
- **Space**, the letter spacing

ECHOCAT Web has the same controls.

## A VHF/UHF-only radio

SSTV is on HF. From 1.14.3, opening SSTV (or Idle Mode starting it) no longer tunes a radio that can't use 20 m or 40 m. The radio is left where it is, and the window's status line says why. A radio with only one of 20 m and 40 m gets that band.

## Modes and MMSSTV

From 1.14.0, pictures from MMSSTV decode in all the common modes:

- **Robot 36** uses the standard 150 ms line when sending and receiving, so its pictures decode in colour instead of green.
- **Scottie 1 and 2, PD-90, PD-120, PD-180 and Robot 72** keep exact line timing. Each line used to come out 1 to 2 % long or short, so those pictures didn't decode.
- SSTV starts its picture once the radio has really keyed, so a radio slow to confirm DATA mode no longer loses the start of the transmission.

## Audio and Drive

- SSTV uses the radio's audio devices from **Settings > Radio**, the same ones as JTCAT. To use different devices for SSTV only, choose them under ⚙ > **Audio** > **Receive** and **Transmit**. If SSTV misbehaves and JTCAT doesn't, check these first: an old device chosen here overrides the radio's.
- **Drive**, in the SSTV window's top bar, is the audio level SSTV sends to the radio. It is **separate from JTCAT's Drive** and starts at 50%. The **PWR** and **SWR** meters beside it show the radio's output live while transmitting.

## No power out on SSTV, but FT8 works

The radio keys, but little or nothing goes out, while JTCAT FT8 reaches full power on the same radio. (If FT8 makes no power either, see [FT8 keys the radio but no power out](https://potacat.com/guides/ft8-no-power-out/) on potacat.com.) Check in this order:

1. **Drive** in the SSTV window. It is its own slider; raise it while watching **PWR**.
2. **⚙ > Audio > Transmit** in the SSTV window. It should be blank (follow My Rigs) or the radio's sound card, not the computer's speakers or an old device.
3. **The radio's mode while SSTV transmits.** JTCAT puts the radio in its data mode (DATA-U, USB-D, DIGU, DATA A), where it takes audio from USB. SSTV may transmit in plain USB or LSB, and many radios take USB/LSB audio from the front microphone, so the computer's audio never reaches the transmitter. Watch the radio's mode display while you transmit. If it shows USB or LSB:
   - set the radio's modulation source for SSB (voice) to its USB or rear input in the radio's menu, or
   - put the radio in its data mode before pressing **TRANSMIT**.
4. **Levels outside POTACAT:** the radio's USB or data MOD level, and on Linux the sound card's output level in the system sound settings.

Watch the ALC as you raise Drive, as for FT8; see [Transmit Level: TX Pwr, Drive and ALC](jtcat.md#transmit-level-tx-pwr-drive-and-alc).
