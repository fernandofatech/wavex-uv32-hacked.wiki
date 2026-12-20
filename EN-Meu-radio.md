# Which radio do I have?

The Hacked Edition is for the **Baofeng UV-32** (big colour screen, GPS and Bluetooth). Before flashing, see which firmware it runs: **on the UV-32 there is no way back to the stock firmware**.

## Step by step

1. Check the model on the label under the battery: it must say **UV-32**.
2. Switch the radio on and look at the start-up screen. WaveX shows the word **WaveX**; the stock firmware does not.
3. On WaveX the version is shown at the bottom of the start-up screen and on the last line of <kbd>OK</kbd> › Settings, as **WaveX 9.0 HX1** or **WaveX 9.0 HX2** (the Hacked Edition) or just **WaveX 9.0** (the original WaveX).
4. Over the cable the [installer](https://uv32.moretes.com/en/instalar-navegador.html) also tells the version: WaveX 8.5 or newer answers with its number; older ones show "8.4 or earlier".

*Illustration, not a photo.* ([illustration on the site](https://uv32.moretes.com/en/meu-radio.html))

## What each result means

| The radio runs | What to do |
| --- | --- |
| Baofeng stock firmware | you can flash with the [installer](https://uv32.moretes.com/en/instalar-navegador.html) or `wx.py`, but **there is no way back**: the original cannot be loaded again |
| WaveX (any version) | flash the Hacked Edition over it; channels and Studio stay |
| WaveX 9.0 HX1 or HX2 | it already is the Hacked Edition; for the hx2 languages, send the pack with the [installer](https://uv32.moretes.com/en/instalar-navegador.html#idioma) |
| Another radio (UV-5R, UV-5R Mini, UV-K5...) | not this one: the file is only for the UV-32 |

> **Danger**
>
> There is no way back to the stock firmware on the UV-32. If you may want the original back, do not flash.

## Decision helper

The interactive version is on the [site](https://uv32.moretes.com/en/meu-radio.html). Answer for each combination:

- **Yes + No WaveX (stock)**: You can flash, but **there is no way back** to the stock firmware. Read the whole [install page](https://github.com/fernandofatech/wavex-uv32-hacked/wiki/EN-Instalar) first.
- **Yes + WaveX**: Flash the Hacked Edition over it with the [installer](https://uv32.moretes.com/en/instalar-navegador.html). Channels and Studio stay.
- **Yes + WaveX 9.0 HX1 / HX2**: You already run the Hacked Edition. To change channels, use the [channel editor](https://uv32.moretes.com/en/canais.html).
- **Any other combination**: Stop here: check the model on the label. The file is only for the UV-32.
