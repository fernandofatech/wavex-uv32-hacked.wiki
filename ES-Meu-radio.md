# ¿Cuál es mi radio?

La Hacked Edition es para el **Baofeng UV-32** (pantalla a color grande, GPS y Bluetooth). Antes de grabar, mira qué firmware tiene: **en el UV-32 no hay vuelta al firmware de fábrica**.

## Paso a paso

1. Mira el modelo en la etiqueta debajo de la batería: tiene que decir **UV-32**.
2. Enciende el radio y mira la pantalla de inicio. WaveX muestra la palabra **WaveX**; el firmware de fábrica no.
3. En WaveX la versión aparece abajo en la pantalla de inicio y en la última línea de <kbd>OK</kbd> › Settings, como **WaveX 9.0 HX1** o **WaveX 9.0 HX2** (la Hacked Edition) o solo **WaveX 9.0** (el WaveX original).
4. Con el cable, el [asistente](https://uv32.moretes.com/es/instalar-navegador.html) también dice la versión: WaveX 8.5 o más nuevo responde con su número; antes aparece "8.4 o anterior".

*Ilustración, no es foto.* ([ilustración en el sitio](https://uv32.moretes.com/es/meu-radio.html))

## Qué quiere decir cada resultado

| El radio tiene | Qué hacer |
| --- | --- |
| Firmware de fábrica de Baofeng | se puede grabar con el [asistente](https://uv32.moretes.com/es/instalar-navegador.html) o `wx.py`, pero **no hay vuelta**: el original no se puede volver a grabar |
| WaveX (cualquier versión) | graba la Hacked Edition encima; canales y Studio se mantienen |
| WaveX 9.0 HX1 o HX2 | ya es la Hacked Edition; para los idiomas de la hx2, envía el paquete con el [asistente](https://uv32.moretes.com/es/instalar-navegador.html#idioma) |
| Otro radio (UV-5R, UV-5R Mini, UV-K5...) | no sirve: el archivo es solo para el UV-32 |

> **Peligro**
>
> No hay vuelta al firmware de fábrica en el UV-32. Si puedes querer el original de vuelta, no grabes.

## Ayuda para decidir

La versión interactiva está en el [sitio](https://uv32.moretes.com/es/meu-radio.html). Respuesta para cada combinación:

- **Sí + Nada de WaveX (fábrica)**: Se puede grabar, pero **no hay vuelta** al firmware de fábrica. Lee entera la [instalación](https://github.com/fernandofatech/wavex-uv32-hacked/wiki/ES-Instalar) antes.
- **Sí + WaveX**: Graba la Hacked Edition encima con el [asistente](https://uv32.moretes.com/es/instalar-navegador.html). Canales y Studio se mantienen.
- **Sí + WaveX 9.0 HX1 / HX2**: Ya tienes la Hacked Edition. Para cambiar canales, usa el [editor de canales](https://uv32.moretes.com/es/canais.html).
- **Cualquier otra combinación**: Detente aquí: mira el modelo en la etiqueta. El archivo es solo para el UV-32.
