# First Launch

On first launch, POTACAT shows a short **Welcome**, one decision per screen. This page describes POTACAT 1.14.10, released 16 December 2026. The short Welcome came in 1.14.9; before that it was one longer screen.

## Step 1: you

- **Callsign.**
- **Grid square.** It can be left blank: distances and the map stay blank until you add one in **Settings > Station**.
- **A look:** Light, Dark or System, and a theme. You can change it any time in **Settings > Display**.
- The **Usage Statistics** box. If it is unticked, nothing is sent.

Licence class, distance unit, QRZ and Idle Mode are not on the Welcome. Set them in Settings when you want them.

## Step 2: where is your radio?

Three buttons: **Here**, **On another computer running POTACAT**, and **No radio yet**.

## Which radio do you have?

After **Here**, type the radio's name ("7300", "FT-710", "Flex") and pick it from the list. POTACAT fills in how it talks to that radio, chooses the USB port when only one port is showing or its name matches the radio, finds a FlexRadio on your network by itself, and shows the radio's own setup notes. You never have to choose a protocol. Press **Save and check it**. If no port shows for your radio, see [CAT Control & Test Connection](cat-control-issues.md); some radios need a USB driver on Windows first.

## Check the radio

POTACAT only listens here; nothing is sent on the air. It checks two things:

- that it can control the radio: turn the dial and the number follows;
- that sound is coming in from the radio. It picks the radio's sound input when its name gives it away.

**Done**, **Finish for now** and **Skip the check** all close the Welcome. Sending audio and a short test transmission are in **Station Setup** (More menu); its reminder card shows once the Welcome is finished. If this screen cannot set up your radio, **Settings > Radio** still has the full editor.

## POTACAT Cloud and your phone

From 1.14.10, a new install offers POTACAT Cloud after the radio check, with two buttons side by side: one starts a POTACAT Cloud trial, the other is **Home network only**. Then phone pairing opens; see [ECHOCAT](../echocat.md).

You can return to the Welcome anytime with **F11**.

**Next:** [Quick Start](../quick-start.md) takes you to your first spot and contact.

**Having trouble?** If POTACAT won't start, crashes on launch, or your antivirus objects, see [Installation Issues](installation-issues.md).

---


