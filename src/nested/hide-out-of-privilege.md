# Hide Out-of-Privilege

Hides spots on frequencies outside your license privileges. Set your license class in **Settings > Station** to enable this.

## United Kingdom

From 1.14.10, **Settings > Station > License Class** has **UK Full**, **UK Intermediate** and **UK Foundation**. Each hides spots outside its bands and draws its bands on the scope and bandspread. The UK classes only filter: they never refuse a transmission. A UK licensee has not yet checked the table, so check it against your own licence.

## United States

From 1.14.9, the licence check follows two rules it used to get wrong:

- **Voice in a data mode counts as phone.** Talking through ECHOCAT with the radio in USB-D or LSB-D is judged as voice, as are the desktop's voice macros, the VFO window's microphone over an Icom network link and voice over a Yaesu SCU-LAN10. Voice in a CW and data segment is refused.
- **CW is allowed in the phone part of a band** for every US licence class, because CW is legal on every amateur frequency (FCC 97.305(a)). CW spots in phone segments are not hidden, and a Guest Pass guest can key CW there too. CW is still refused where your class has no privileges at all.


