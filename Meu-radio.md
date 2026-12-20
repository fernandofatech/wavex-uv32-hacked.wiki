# Qual é o meu rádio?

A Hacked Edition é para o **Baofeng UV-32** (tela colorida grande, GPS e Bluetooth). Antes de gravar, veja em que firmware ele está: **no UV-32 não existe volta ao firmware de fábrica**.

## Passo a passo

1. Confira o modelo na etiqueta embaixo da bateria: precisa dizer **UV-32**.
2. Ligue o rádio e olhe a tela de abertura. O WaveX mostra a palavra **WaveX**; o firmware de fábrica não mostra.
3. No WaveX, a versão aparece embaixo na tela de abertura e na última linha de <kbd>OK</kbd> › Settings, como **WaveX 9.0 HX1** ou **WaveX 9.0 HX2** (a Hacked Edition) ou só **WaveX 9.0** (o WaveX original).
4. Com o cabo, o [assistente](https://uv32.moretes.com/instalar-navegador.html) também diz a versão: o WaveX 8.5 ou mais novo responde com o número; antes disso aparece "8.4 ou anterior".

*Ilustração, não é foto.* ([ilustração no site](https://uv32.moretes.com/meu-radio.html))

## O que cada resultado quer dizer

| O rádio está em | O que fazer |
| --- | --- |
| Firmware de fábrica da Baofeng | dá para gravar pelo [assistente](https://uv32.moretes.com/instalar-navegador.html) ou pelo `wx.py`, mas **não tem volta**: o original não pode ser regravado |
| WaveX (qualquer versão) | grave a Hacked Edition por cima; canais e Studio continuam |
| WaveX 9.0 HX1 ou HX2 | já é a Hacked Edition; para os idiomas da hx2, mande o pacote pelo [assistente](https://uv32.moretes.com/instalar-navegador.html#idioma) |
| Outro rádio (UV-5R, UV-5R Mini, UV-K5...) | não serve: o arquivo é só para o UV-32 |

> **Perigo**
>
> Não existe volta ao firmware de fábrica no UV-32. Se você pode querer o original de volta, não grave.

## Ajuda para decidir

A versão interativa está no [site](https://uv32.moretes.com/meu-radio.html). Resposta para cada combinação:

- **Sim + Nada de WaveX (fábrica)**: Dá para gravar, mas **não tem volta** ao firmware de fábrica. Leia a [instalação](https://github.com/fernandofatech/wavex-uv32-hacked/wiki/Instalar) inteira antes.
- **Sim + WaveX**: Grave a Hacked Edition por cima pelo [assistente](https://uv32.moretes.com/instalar-navegador.html). Canais e Studio continuam.
- **Sim + WaveX 9.0 HX1 ou HX2**: Você já está na Hacked Edition. Para mexer nos canais, use o [editor de canais](https://uv32.moretes.com/canais.html).
- **Qualquer outra combinação**: Pare aqui: confira o modelo na etiqueta. O arquivo é só para o UV-32.
