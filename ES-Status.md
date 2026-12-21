# Estado de las pruebas

Lo que cada versión ya pasó. "En un radio" quiere decir un UV-32 grabado por el cable con `tools/wx.py`.

| Versión | Base | Cómo se probó |
| --- | --- | --- |
| hx3 (hx-9.2.1) | WaveX 9.0 | **sí, en un radio** |
| hx2 (hx-9.1.1) | WaveX 9.0 | **sí, en un radio** |
| hx1 (hx-9.0.1) | WaveX 9.0 | **sí, en un radio** |

## Herramientas del sitio

| Herramienta | Estado |
| --- | --- |
| Asistente desde el navegador (copia, instalar, voz, Studio) | **probado en un radio** |
| Editor de canales: leer, editar, exportar | probado en el ordenador (pruebas en Node contra `wx.py`) |
| Editor de canales: grabar en el radio | **probado en un radio** (el mismo camino de `wx.py channels`) |
| Satélites: calcular y grabar en el radio | **probado en un radio** (la imagen de la página, grabada con la misma rutina, leída idéntica) |

## CI

Cada envío a la rama `hacked` compila el firmware y publica el sitio. Los sellos de abajo vienen directo de GitHub Actions.

[![Build](https://github.com/fernandofatech/wavex-uv32-hacked/actions/workflows/build.yml/badge.svg?branch=hacked)](https://github.com/fernandofatech/wavex-uv32-hacked/actions/workflows/build.yml) [![Pages](https://github.com/fernandofatech/wavex-uv32-hacked/actions/workflows/pages.yml/badge.svg?branch=hacked)](https://github.com/fernandofatech/wavex-uv32-hacked/actions/workflows/pages.yml)

¿Encontraste un problema? Abre un [issue](https://github.com/fernandofatech/wavex-uv32-hacked/issues) con la versión que aparece en Settings.
