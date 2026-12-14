# DM-36 receiver tools

## Menus

Open **Settings > Display > Large text**. Off gives compact menu labels. On keeps larger labels. This applies to lists, Bubble styles, the main menu and Quick. The selected color scheme stays in place.

## Finding a nearby FM signal

Open **Tools > Frequency Copy** or, in the VFO, **Quick > # > Frequency Copy**. Select a VHF or UHF frequency first. Hardware capture searches the corresponding band (136–174 or 400–480 MHz). A nearby steady FM transmission can yield a frequency and a verified CTCSS or DCS tone. A carrier can be captured without a tone. **Save RX Only** creates a receive-only memory. **Back** leaves the tool. **Frequency Scan** remains a separate sweep.

## Identifying a digital signal

Tune the receive frequency. Select **Tools > Digital Search** or, in the VFO, **Quick > # > Digital Search**. This checks the selected frequency. If AUTO is already listening, it opens the current result. Exit with **Back** to return to normal reception. An AUTO channel continues to listen.

On an AUTO channel or VFO the bottom row of Home displays the verified signal while held. Notifications have priority. The search screen also shows the details. A code or talkgroup appears only when available.

| Example | Meaning |
| --- | --- |
| DMR CC0 TS2 TG334 | Color code 0, slot 2, group 334 |
| P25 NAC0AF TG42 | Hexadecimal network access code 0AF, group 42 |
| NXDN48 RAN0 TG42 | RAN 0, group 42 |
| NXDN96 RAN63 | RAN 63, no group identified |

Control traffic may have no active group. A carrier alone cannot supply these identifiers. No transmit settings are copied. Validate with a known signal on the target radio before relying on a saved result.
