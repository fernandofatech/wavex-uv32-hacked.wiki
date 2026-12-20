# Satélites

El app **Satellites** (grupo Sky & map) muestra los próximos pases, cuánto falta y la elevación máxima.

<table><tr><td align="center"><img src="https://uv32.moretes.com/img/telas/satelites.png" alt="Lista de próximos pases: ISS, SO-50, AO-91 y otros" width="200"><br><sub>Próximos pases (ilustración)</sub></td><td align="center"><img src="https://uv32.moretes.com/img/telas/satelite_passagem.png" alt="Pase de la ISS con mapa del cielo, azimut, elevación y Doppler" width="200"><br><sub>Siguiendo un pase (ilustración)</sub></td></tr></table>

1. Elija con <kbd>▲</kbd> <kbd>▼</kbd> y presione <kbd>OK</kbd>. Puede entrar antes de que el satélite salga: el radio se queda esperando.
2. El **mapa del cielo** **HX** muestra el recorrido (norte arriba, horizonte y 45 grados): el punto verde es donde sale, el cuadrado es donde está ahora.
3. **Az** es hacia dónde apuntar la antena, **El** la elevación. El **Doppler** se corrige solo.
4. En un satélite FM con enlace de subida, el <kbd>PTT</kbd> transmite en el uplink con el tono correcto, siempre dentro de las bandas de radioaficionado de la región elegida.
5. <kbd>Back</kbd> vuelve a la lista.

## Actualizar los pases

Los pases se calculan en la computadora para su posición y se cargan por el cable al chip de memoria del radio. Lo más fácil es la página **[Satélites en el radio](https://uv32.moretes.com/es/satelites.html)**: localizador, latitud y longitud o la ubicación del navegador, la lista de satélites con bajada, subida, tono y modo, y un botón para grabar (Chrome o Edge). Su posición queda solo en su navegador.

Desde una terminal, con el `tools/wx.py` del repositorio: `python3 tools/wx.py --port PORTA sat satelites.json`, donde el JSON lista los archivos TLE (`tle_files`), los satélites (`satellites`, con nombre y NORAD) y su localizador (`locator`). `--days` dice cuántos días calcular (por defecto 10). Sin pases el app dice `No passes loaded`; con todos vencidos, `All past: get new ones`.

**HX** Cada satélite puede tener su propio modo de recepción (FM, NFM, AM, USB). El panel de la pantalla de inicio muestra el próximo pase.

---

Anterior: [Apps](https://github.com/fernandofatech/wavex-uv32-hacked/wiki/ES-Manual-Apps) · Siguiente: [Ajustes](https://github.com/fernandofatech/wavex-uv32-hacked/wiki/ES-Manual-Ajustes)
