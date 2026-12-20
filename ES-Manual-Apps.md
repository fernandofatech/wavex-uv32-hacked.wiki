# Apps

<kbd>OK</kbd> en la pantalla de inicio abre la lista de apps en **cuatro grupos de seis** **HX**. <kbd>▲</kbd> <kbd>▼</kbd> avanzan, <kbd>P1</kbd> <kbd>P2</kbd> (o <kbd>0</kbd>) cambian de grupo, <kbd>1</kbd> a <kbd>6</kbd> abren directo, <kbd>Back</kbd> sale de cualquier app.

<table><tr><td align="center"><img src="https://uv32.moretes.com/img/telas/menu_radio.png" alt="Grupo Radio" width="200"><br><sub>Radio, 1/4</sub></td><td align="center"><img src="https://uv32.moretes.com/img/telas/menu_ceu.png" alt="Grupo Sky and map" width="200"><br><sub>Sky &amp; map, 2/4</sub></td><td align="center"><img src="https://uv32.moretes.com/img/telas/menu_sinais.png" alt="Grupo Signals" width="200"><br><sub>Signals, 3/4</sub></td></tr><tr><td align="center"><img src="https://uv32.moretes.com/img/telas/menu_ferramentas.png" alt="Grupo Tools" width="200"><br><sub>Tools, 4/4</sub></td></tr></table>

## Radio

| App | Qué hace |
| --- | --- |
| Scan | activa el escaneo ([Escaneo](https://github.com/fernandofatech/wavex-uv32-hacked/wiki/ES-Manual-Varredura)) |
| Scope | espectro alrededor de la frecuencia, en barras y cascada. <kbd>▲</kbd> <kbd>▼</kbd> lo mueven, <kbd>P1</kbd> <kbd>P2</kbd> cambian el ancho, <kbd>OK</kbd> va a escuchar el pico |
| FM radio | el radio FM comercial ([Lados A y B, radio FM](https://github.com/fernandofatech/wavex-uv32-hacked/wiki/ES-Manual-Lados-e-fm)) |
| Dual watch | activa y desactiva la escucha de los dos lados |
| Repeaters | las cinco repetidoras más cercanas por GPS, con desplazamiento, tono, distancia y dirección. La lista se carga por el cable. <kbd>OK</kbd> sintoniza |
| Settings | todos los ajustes ([Ajustes](https://github.com/fernandofatech/wavex-uv32-hacked/wiki/ES-Manual-Ajustes)) |

## Sky & map

| App | Qué hace |
| --- | --- |
| Satellites | próximos pases, mapa del cielo y Doppler ([Satélites](https://github.com/fernandofatech/wavex-uv32-hacked/wiki/ES-Manual-Satelites)) |
| GPS | fix, satélites, posición, altitud, velocidad, rumbo y hora. <kbd>P2</kbd> ingresa su posición a mano |
| Compass | rumbo del GPS (solo apunta en movimiento) |
| APRS | baliza de posición APRS. <kbd>#</kbd> ingresa el indicativo, <kbd>P1</kbd> <kbd>P2</kbd> el SSID, <kbd>OK</kbd> envía ahora, <kbd>▲</kbd> <kbd>▼</kbd> el intervalo. Transmite: solo con licencia y dentro de las bandas |
| Waypoints | seis lugares guardados con distancia y dirección. <kbd>P2</kbd> guarda donde usted está |
| Sweep | recorre una banda completa y lista las señales encontradas |

## Signals

| App | Qué hace |
| --- | --- |
| S-meter | aguja grande con pico y dBm; <kbd>OK</kbd> guarda la lectura para comparar antenas |
| Hunt | cacería del zorro: intensidad de una frecuencia en dBm, grande, con pico. **HX** pitido que sube con la señal (solo con el squelch abierto) |
| CW | **HX** práctica de Morse con marcador. <kbd>P1</kbd> envía `DE` y su indicativo, <kbd>P2</kbd> un `CQ`, como MCW (tono de 700 Hz en FM), solo en las bandas permitidas |
| Text | mensajes cortos entre radios con WaveX, con confirmación de entrega. Sin nada escrito, <kbd>OK</kbd> envía su posición |
| Pager | **HX** recibe mensajes POCSAG |
| DTMF | cada tecla envía su tono DTMF; muestra los dígitos escuchados |

## Tools

| App | Qué hace |
| --- | --- |
| Bands | **HX** lleva el VFO a una banda brasileña, con modo y paso ([Canales y VFO](https://github.com/fernandofatech/wavex-uv32-hacked/wiki/ES-Manual-Canais-e-vfo#elegir-la-banda-app-bands-hx)) |
| Counter | lee la frecuencia (y el tono) de un radio que transmite cerca; <kbd>OK</kbd> la copia al VFO |
| Timer | cronómetro (<kbd>OK</kbd>, <kbd>*</kbd> pone en cero) y cuenta regresiva (<kbd>#</kbd>, <kbd>▲</kbd> <kbd>▼</kbd> minutos) |
| Tools | registro de lo escuchado, práctica de Morse de oído, prueba de antena, registros del chip, verificación del radio y el enlace con el sitio |
| SOS | **HX** baliza de emergencia, vea abajo |

## SOS **HX**

Una baliza de emergencia: con el SOS activo, el radio envía cada minuto un paquete APRS con su posición y el texto `SOS EMERGENCY - NEED HELP`, y la pantalla muestra la cuenta y la posición. **Solo se arma si usted presiona <kbd>OK</kbd> dentro del app.** Necesita el indicativo en APRS y una posición (GPS o ingresada a mano). Transmite, dentro de las bandas de radioaficionado. Úselo solo en una emergencia de verdad.

Los juegos de WaveX (Tetris, Pac-Man, Snake y Flappy) salieron de la Hacked Edition para dar lugar a Bands, CW y Pager.

---

Anterior: [Novedades de la hx2](https://github.com/fernandofatech/wavex-uv32-hacked/wiki/ES-Manual-Novidades-hx2) · Siguiente: [Satélites](https://github.com/fernandofatech/wavex-uv32-hacked/wiki/ES-Manual-Satelites)
