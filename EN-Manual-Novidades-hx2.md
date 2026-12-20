# What is new in hx2 **hx2**

> **Warning**
>
> hx2 was tested on the computer and in an emulator that runs the firmware itself, **not on a radio yet**. If you do not want to be first, stay on hx1, which was tested on a UV-32.

No key changed its job and no old feature was removed. The transmit lock (144-148 and 430-440 MHz), voice off by default and a firmware with nobody's call sign stay the same.

## Portuguese, English and Spanish

<kbd>OK</kbd> › Settings, page 9 (key <kbd>9</kbd>), first row, **Language**: PT-BR, EN or ES. <kbd>OK</kbd> or <kbd>P2</kbd> goes forward, <kbd>P1</kbd> back, and every word changes at once.

The Portuguese and Spanish words live in a **separate pack** in the radio memory (`idiomas-hx.lng`, 13 KB, at 0x1F9000). **Without the pack the radio shows English.** The [browser installer](https://uv32.moretes.com/en/instalar-navegador.html#idioma) sends the pack right after flashing; from the terminal: `python3 tools/wx.py --port PORT lang idiomas-hx.lng`.

<table><tr><td align="center"><img src="https://uv32.moretes.com/img/telas/hx2-en-7-settings-language.png" alt="Settings, page 9, with the Language row" width="200"><br><sub>Language</sub></td><td align="center"><img src="https://uv32.moretes.com/img/telas/hx2-en-1-home.png" alt="Home screen in English" width="200"><br><sub>Home screen</sub></td></tr></table>

## 20-block meter with peak

The card meter has **20 blocks** (S9 on the 12th), as on the UV-5R Mini Hacked Edition. It falls one block per reading, so it stays steady, and the **peak of the last 2 s** shows in yellow.

<table><tr><td align="center"><img src="https://uv32.moretes.com/img/telas/hx2-en-2-signal-peak.png" alt="Meter with the peak in yellow" width="200"><br><sub>Signal and peak</sub></td></tr></table>

## Transmit screen

With PTT held, the lower panel becomes the transmit screen: **ON AIR**, the TX frequency (offset included) and the **3:00** limit. Power and time left stay on the card, and the meter turns all red.

<table><tr><td align="center"><img src="https://uv32.moretes.com/img/telas/hx2-en-3-on-air.png" alt="ON AIR transmit screen" width="200"><br><sub>ON AIR</sub></td></tr></table>

## TX refused with the reason

When the radio does not transmit, the panel says **CAN'T TRANSMIT** in red and the reason, with the bands allowed:

| Reason | When |
| --- | --- |
| Channel busy | busy lock on and someone talking on the channel |
| Alert ended | PTT only ended the time alert |
| 3 min limit | the 3 minutes of this press are over; release and press again |
| FM radio mode | the radio is in FM broadcast mode |
| Listen-only chan. | the channel is marked listen only |
| Outside the bands | the TX frequency (offset included) is outside 144-148 and 430-440 MHz |

<table><tr><td align="center"><img src="https://uv32.moretes.com/img/telas/hx2-en-4-tx-refused.png" alt="TX refused: outside the bands" width="200"><br><sub>CAN'T TRANSMIT</sub></td></tr></table>

## Hints line and Settings by number

The last line of the panel is now a **hints line**: "OK Apps  # Scan" when idle, "Scan  Back: skip" while scanning; with a signal it still shows the signal and the tone.

In Settings **each digit is a page** of five rows: <kbd>1</kbd> = rows 1 to 5, <kbd>2</kbd> = 6 to 10 ... <kbd>9</kbd> = 41 to 45, <kbd>0</kbd> = 46 on. On the MDC ID row the digits still type the ID.

<table><tr><td align="center"><img src="https://uv32.moretes.com/img/telas/hx2-en-5-apps.png" alt="Apps list" width="200"><br><sub>Apps</sub></td><td align="center"><img src="https://uv32.moretes.com/img/telas/hx2-en-6-settings.png" alt="Settings" width="200"><br><sub>Settings</sub></td></tr></table>

## What to test on a radio

- Settings › Language switches everything to PT-BR, EN and ES with the pack written; without the pack everything stays in English.
- The radio switches off normally with the knob after browsing the menus in Portuguese.
- PTT on 146.520 (ON AIR) and on 450.000 (CAN'T TRANSMIT, outside the bands, nothing goes on air).
- Steady meter with a real signal; the yellow peak goes away after 2 s.
- Digits in Settings jump pages; on the MDC ID row they still type the ID.

Files in [release hx-9.1.1](https://github.com/fernandofatech/wavex-uv32-hacked/releases/tag/hx-9.1.1); the full key list is in [docs/teclas-hx.md](https://github.com/fernandofatech/wavex-uv32-hacked/blob/hacked/docs/teclas-hx.md) (Portuguese).

---

Previous: [Sides A and B, FM radio](https://github.com/fernandofatech/wavex-uv32-hacked/wiki/EN-Manual-Lados-e-fm) · Next: [Apps](https://github.com/fernandofatech/wavex-uv32-hacked/wiki/EN-Manual-Apps)
