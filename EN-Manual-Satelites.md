# Satellites

The **Satellites** app (Sky & map group) shows the next passes, how long until each one and the maximum elevation.

<table><tr><td align="center"><img src="https://uv32.moretes.com/img/telas/satelites.png" alt="List of next passes: ISS, SO-50, AO-91 and others" width="200"><br><sub>Next passes (illustration)</sub></td><td align="center"><img src="https://uv32.moretes.com/img/telas/satelite_passagem.png" alt="ISS pass with sky map, azimuth, elevation and Doppler" width="200"><br><sub>Following a pass (illustration)</sub></td></tr></table>

1. Choose with <kbd>▲</kbd> <kbd>▼</kbd> and press <kbd>OK</kbd>. You can go in before the satellite rises: the radio waits.
2. The **sky map** **HX** shows the track (north up, horizon and 45 degrees): the green dot is where it rises, the square is where it is now.
3. **Az** is where to point the antenna, **El** the elevation. **Doppler** is corrected automatically.
4. On an FM satellite with an uplink, <kbd>PTT</kbd> transmits on the uplink with the right tone, always inside the amateur bands of the region chosen.
5. <kbd>Back</kbd> goes back to the list.

## Updating the passes

The passes are calculated on the computer for your position and loaded over the cable into the radio's memory chip. The easy way is the **[Satellites on the radio](https://uv32.moretes.com/en/satelites.html)** page: grid locator, latitude and longitude or the browser location, the satellite list with downlink, uplink, tone and mode, and a button to write it (Chrome or Edge). Your position stays in your browser.

From a terminal, with `tools/wx.py` from the repository: `python3 tools/wx.py --port PORTA sat satelites.json`, where the JSON lists the TLE files (`tle_files`), the satellites (`satellites`, with name and NORAD number) and your grid locator (`locator`). `--days` says how many days to calculate (default 10). `PORTA` is your serial port. With no passes the app says `No passes loaded`; when all have expired, `All past: get new ones`.

**HX** Each satellite can have its own receive mode (FM, NFM, AM, USB). The home screen panel shows the next pass.

---

Previous: [Apps](https://github.com/fernandofatech/wavex-uv32-hacked/wiki/EN-Manual-Apps) · Next: [Settings](https://github.com/fernandofatech/wavex-uv32-hacked/wiki/EN-Manual-Ajustes)
