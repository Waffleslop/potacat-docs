# DXCC Tracker

Enable the DXCC Tracker in the Spots dropdown → Events & Awards → check **DXCC Tracker**, then click **Board**.

The tracker shows a band × entity matrix of your worked DXCC entities. It reads from your POTACAT logfile (no separate ADIF import needed).

Features:
- Band and mode filter dropdowns
- Entity count and DXCC Challenge score (total band-entity slots)
- **"DXCC!"** badge when your log has 100 entities

On an ADIF log the tracker counts every entity in the log, confirmed or not. From 1.14.5 it says **worked** there, for example *Challenge: N worked* and *100 entities worked*. A Log4OM log, which counts confirmed contacts only, still says **confirmed**.



> **Note:** From 1.14.0, eQSL and ClubLog confirmations count as confirmed, as LoTW and paper cards do. From 1.14.10, a contact QRZ shows as confirmed counts too.
