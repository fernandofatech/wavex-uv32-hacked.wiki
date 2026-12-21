# Status dos testes

O que cada versão já passou. "Num rádio" quer dizer um UV-32 gravado pelo cabo com o `tools/wx.py`.

| Versão | Base | Como foi testado |
| --- | --- | --- |
| hx3 (hx-9.2.1) | WaveX 9.0 | **sim, num rádio** |
| hx2 (hx-9.1.1) | WaveX 9.0 | **sim, num rádio** |
| hx1 (hx-9.0.1) | WaveX 9.0 | **sim, num rádio** |

## Ferramentas do site

| Ferramenta | Estado |
| --- | --- |
| Assistente pelo navegador (backup, instalar, voz, Studio) | **testado num rádio** |
| Editor de canais: ler, editar, exportar | testado no computador (testes em Node contra o `wx.py`) |
| Editor de canais: gravar no rádio | **testado num rádio** (o mesmo caminho do `wx.py channels`) |
| Satélites: calcular e gravar no rádio | **testado num rádio** (a imagem da página, gravada com a mesma rotina, lida de volta idêntica) |

## CI

Cada envio para o ramo `hacked` compila o firmware e publica o site. Os selos abaixo vêm direto do GitHub Actions.

[![Build](https://github.com/fernandofatech/wavex-uv32-hacked/actions/workflows/build.yml/badge.svg?branch=hacked)](https://github.com/fernandofatech/wavex-uv32-hacked/actions/workflows/build.yml) [![Pages](https://github.com/fernandofatech/wavex-uv32-hacked/actions/workflows/pages.yml/badge.svg?branch=hacked)](https://github.com/fernandofatech/wavex-uv32-hacked/actions/workflows/pages.yml)

Achou um problema? Abra uma [issue](https://github.com/fernandofatech/wavex-uv32-hacked/issues) com a versão que aparece em Settings.
