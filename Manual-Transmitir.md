# Transmitir

Segure o <kbd>PTT</kbd> e fale; solte para ouvir. A linha do nome fica vermelha com a potência e o tempo que resta: cada transmissão dura no máximo 3 minutos (`3 min limit`).

## Onde transmite **HX**

Só em faixas de radioamador, as da **região** escolhida em <kbd>OK</kbd> › Settings › **Região** (desde a hx3). De fábrica a região é o **Brasil**: **144 a 148 MHz** e **430 a 440 MHz**. A conferência é feita na frequência que sai de verdade, já com o desvio da repetidora. Aviação, marítimo, serviços, PMR, FRS e todo o resto são **só recepção**: o PTT mostra `No TX here` e o painel de baixo diz `RX only`.

O WaveX original deixa transmitir também em 222-225 MHz, 420-450 MHz, GMRS e na faixa de fábrica. A Hacked Edition fica só nas faixas de radioamador da região escolhida, de propósito: GMRS e a faixa de fábrica nunca voltam.

### Região de radioamador (hx3)

A trava não sai: o rádio continua transmitindo só dentro de faixas de radioamador. A **Região** só troca a tabela. A recepção continua livre.

| Região | Transmite em |
| --- | --- |
| Brasil (padrão de fábrica) | 144-148 e 430-440 MHz |
| UIT R1 (Europa, África) | 144-146 e 430-440 MHz |
| UIT R2 (Américas) | 144-148, 222-225 e 420-450 MHz |
| UIT R3 (Ásia, Oceania) | 144-148 e 430-440 MHz |

Para trocar: <kbd>OK</kbd> › Settings, página 9 (tecla <kbd>9</kbd>), linha **Região**. <kbd>P2</kbd> ou <kbd>P1</kbd> escolhem; a linha de baixo mostra, em laranja, **Opere so dentro da sua licenca**. <kbd>OK</kbd> confirma e grava. Sair da linha sem <kbd>OK</kbd> deixa a região de antes. A conferência vale também para CW, DTMF, APRS e satélites. 50-54 MHz não entra: o UV-32 não transmite ali.

Não existe região, menu ou senha que libere transmissão fora de faixas de radioamador, e a faixa de fábrica do WaveX nunca é oferecida. **Cada um opera dentro da própria licença**: no Brasil, isso é o certificado e o indicativo da Anatel.

<table><tr><td align="center"><img src="https://uv32.moretes.com/img/telas/hx3-pt-regiao.png" alt="Settings com a linha Região e o aviso Opere só dentro da sua licença" width="200"><br><sub>Região e o aviso</sub></td></tr></table>

> **Nota**
>
> Transmitir exige o certificado de operador de radioamador e o indicativo da Anatel.

## Potência

Segure <kbd>P2</kbd>: Low, Mid, High. Ou Settings › TX power. Com a bateria quase vazia o rádio usa Low.

## Repetidoras

Segure <kbd>#</kbd> para a tela do desvio. Digite em kHz (600, 5000), <kbd>▲</kbd> para +, <kbd>▼</kbd> para −, <kbd>OK</kbd> grava. A tela mostra a frequência de recepção e a de transmissão. Cada canal guarda o seu desvio; no VFO, sem nada digitado, o plano de faixa propõe um. Confira sempre na tela.

<table><tr><td align="center"><img src="https://uv32.moretes.com/img/telas/offset.png" alt="Tela Offset com -0.600 MHz, TX 145.700 e tom 67.0" width="200"><br><sub>Desvio (ilustração)</sub></td></tr></table>

Segure <kbd>Back</kbd> para o **reverso** (`REV`): ouvir a entrada da repetidora.

**Tom automático:** enquanto você ouve uma repetidora, o WaveX lê o tom CTCSS que ela manda e usa esse tom na transmissão (`A88.5` na linha de detalhe).

## Tons

Settings › **CTCSS** ou **DCS**: tom de recepção e de transmissão em linhas separadas. Digite <kbd>8</kbd><kbd>8</kbd><kbd>5</kbd> para 88,5 Hz, <kbd>#</kbd> desliga. Um canal usa o seu próprio tom.

## Outros

| Ajuste | Faz |
| --- | --- |
| 1750 Hz | tom de meio segundo no começo de cada transmissão |
| Roger | `K` em Morse (HX), bipe ou ID MDC1200 ao soltar o PTT |
| Busy lock | não transmite com sinal no canal |
| VOX | transmite com a voz (1 a 5) |
| Tail cut | limpa a cauda ao soltar |
| TX = Off | o rádio nunca transmite |

## Quando não transmite

| Mensagem | Por quê |
| --- | --- |
| `No TX here` | fora das faixas de radioamador da região escolhida (já com o desvio), ou canal só de escuta |
| `TX off: Settings > TX` | Settings › TX está em Off |
| `TX locked: this build` | firmware gravado como só recepção |
| `Busy` | trava de ocupado ligada e há sinal |
| `3 min limit` | solte e aperte de novo |

---

Anterior: [Varredura](https://github.com/fernandofatech/wavex-uv32-hacked/wiki/Manual-Varredura) · Próxima: [Lados A e B, rádio FM](https://github.com/fernandofatech/wavex-uv32-hacked/wiki/Manual-Lados-e-fm)
