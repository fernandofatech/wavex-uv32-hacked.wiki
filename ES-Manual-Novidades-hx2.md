# Novedades de la hx2 **hx2**

> **Atención**
>
> La hx2 se probó en el ordenador y en un emulador que ejecuta el propio firmware, **aún no en un radio**. Si no quieres ser el primero, quédate en la hx1, que se probó en un UV-32.

Ninguna tecla cambió de función y no se quitó ninguna función antigua. El bloqueo de transmisión (144-148 y 430-440 MHz), la voz apagada de fábrica y el firmware sin indicativo de nadie siguen iguales.

## Portugués, inglés y español

<kbd>OK</kbd> › Settings, página 9 (tecla <kbd>9</kbd>), primera fila, **Idioma**: PT-BR, EN o ES. <kbd>OK</kbd> o <kbd>P2</kbd> avanza, <kbd>P1</kbd> vuelve, y todas las palabras cambian al instante.

Las palabras en portugués y español van en un **paquete aparte** en la memoria del radio (`idiomas-hx.lng`, 13 KB, en 0x1F9000). **Sin el paquete el radio muestra inglés.** El [asistente desde el navegador](https://uv32.moretes.com/es/instalar-navegador.html#idioma) envía el paquete justo después de grabar; desde la terminal: `python3 tools/wx.py --port PUERTO lang idiomas-hx.lng`.

<table><tr><td align="center"><img src="https://uv32.moretes.com/img/telas/hx2-es-7-settings-language.png" alt="Settings, página 9, con la fila Idioma" width="200"><br><sub>Idioma</sub></td><td align="center"><img src="https://uv32.moretes.com/img/telas/hx2-es-1-home.png" alt="Pantalla de inicio en español" width="200"><br><sub>Pantalla de inicio</sub></td></tr></table>

## Medidor de 20 bloques con pico

El medidor de la tarjeta tiene **20 bloques** (S9 en el 12.º), como en el UV-5R Mini Hacked Edition. Baja un bloque por lectura, así que queda estable, y el **pico de los últimos 2 s** aparece en amarillo.

<table><tr><td align="center"><img src="https://uv32.moretes.com/img/telas/hx2-es-2-signal-peak.png" alt="Medidor con el pico en amarillo" width="200"><br><sub>Señal y pico</sub></td></tr></table>

## Pantalla de transmisión

Con el PTT apretado, el panel de abajo pasa a ser la pantalla de transmisión: **AL AIRE**, la frecuencia de TX (ya con el desplazamiento) y el límite de **3:00**. La potencia y el tiempo que queda siguen en la tarjeta, y el medidor se pone todo rojo.

<table><tr><td align="center"><img src="https://uv32.moretes.com/img/telas/hx2-es-3-on-air.png" alt="Pantalla de transmisión al aire" width="200"><br><sub>Al aire</sub></td></tr></table>

## TX rechazado con el motivo

Cuando el radio no transmite, el panel dice **NO TRANSMITE** en rojo y el motivo, con las bandas permitidas:

| Motivo | Cuándo |
| --- | --- |
| canal ocupado | busy lock encendido y alguien hablando en el canal |
| fin del aviso | el PTT solo terminó el aviso de tiempo |
| límite de 3 min | se acabaron los 3 minutos de esta pulsación; suelta y aprieta de nuevo |
| modo radio FM | el radio está en la radio FM |
| canal solo escucha | el canal está marcado como solo escucha |
| fuera de las bandas | la frecuencia de TX (ya con el desplazamiento) está fuera de 144-148 y 430-440 MHz |

<table><tr><td align="center"><img src="https://uv32.moretes.com/img/telas/hx2-es-4-tx-refused.png" alt="TX rechazado: fuera de las bandas" width="200"><br><sub>No transmite</sub></td></tr></table>

## Barra de pistas y Settings por número

La última línea del panel pasó a ser una **barra de pistas**: "OK Apps  # Scan" en reposo, "Scan  Back: skip" barriendo; con señal sigue mostrando la señal y el tono.

En Settings **cada dígito es una página** de cinco filas: <kbd>1</kbd> = filas 1 a 5, <kbd>2</kbd> = 6 a 10 ... <kbd>9</kbd> = 41 a 45, <kbd>0</kbd> = 46 en adelante. En la fila MDC ID los dígitos siguen escribiendo el ID.

<table><tr><td align="center"><img src="https://uv32.moretes.com/img/telas/hx2-es-5-apps.png" alt="Lista de apps" width="200"><br><sub>Apps</sub></td><td align="center"><img src="https://uv32.moretes.com/img/telas/hx2-es-6-settings.png" alt="Settings" width="200"><br><sub>Settings</sub></td></tr></table>

## Qué probar en un radio

- Settings › Idioma cambia todo a PT-BR, EN y ES con el paquete grabado; sin el paquete todo queda en inglés.
- El radio se apaga normalmente con la perilla después de navegar los menús en portugués.
- PTT en 146.520 (al aire) y en 450.000 (no transmite, fuera de las bandas, nada sale al aire).
- Medidor estable con señal real; el pico amarillo desaparece después de 2 s.
- Los dígitos en Settings saltan de página; en la fila MDC ID siguen escribiendo el ID.

Archivos en la [versión hx-9.1.1](https://github.com/fernandofatech/wavex-uv32-hacked/releases/tag/hx-9.1.1); la lista completa de teclas está en [docs/teclas-hx.md](https://github.com/fernandofatech/wavex-uv32-hacked/blob/hacked/docs/teclas-hx.md) (en portugués).

---

Anterior: [Lados A y B, radio FM](https://github.com/fernandofatech/wavex-uv32-hacked/wiki/ES-Manual-Lados-e-fm) · Siguiente: [Apps](https://github.com/fernandofatech/wavex-uv32-hacked/wiki/ES-Manual-Apps)
