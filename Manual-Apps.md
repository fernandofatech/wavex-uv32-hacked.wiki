# Apps

<kbd>OK</kbd> na tela inicial abre a lista de apps em **quatro grupos de seis** **HX**. <kbd>▲</kbd> <kbd>▼</kbd> andam, <kbd>P1</kbd> <kbd>P2</kbd> (ou <kbd>0</kbd>) trocam de grupo, <kbd>1</kbd> a <kbd>6</kbd> abrem direto, <kbd>Back</kbd> sai de qualquer app.

<table><tr><td align="center"><img src="https://uv32.moretes.com/img/telas/menu_radio.png" alt="Grupo Radio" width="200"><br><sub>Radio, 1/4</sub></td><td align="center"><img src="https://uv32.moretes.com/img/telas/menu_ceu.png" alt="Grupo Sky and map" width="200"><br><sub>Sky &amp; map, 2/4</sub></td><td align="center"><img src="https://uv32.moretes.com/img/telas/menu_sinais.png" alt="Grupo Signals" width="200"><br><sub>Signals, 3/4</sub></td></tr><tr><td align="center"><img src="https://uv32.moretes.com/img/telas/menu_ferramentas.png" alt="Grupo Tools" width="200"><br><sub>Tools, 4/4</sub></td></tr></table>

## Radio

| App | O que faz |
| --- | --- |
| Scan | liga a varredura ([Varredura](https://github.com/fernandofatech/wavex-uv32-hacked/wiki/Manual-Varredura)) |
| Scope | espectro em volta da frequência, em barras e cascata. <kbd>▲</kbd> <kbd>▼</kbd> movem, <kbd>P1</kbd> <kbd>P2</kbd> mudam a largura, <kbd>OK</kbd> vai ouvir o pico |
| FM radio | o rádio FM comercial ([Lados A e B, rádio FM](https://github.com/fernandofatech/wavex-uv32-hacked/wiki/Manual-Lados-e-fm)) |
| Dual watch | liga e desliga a escuta dos dois lados |
| Repeaters | as cinco repetidoras mais perto pelo GPS, com desvio, tom, distância e direção. A lista vai pelo cabo. <kbd>OK</kbd> sintoniza |
| Settings | todos os ajustes ([Ajustes](https://github.com/fernandofatech/wavex-uv32-hacked/wiki/Manual-Ajustes)) |

## Sky & map

| App | O que faz |
| --- | --- |
| Satellites | próximas passagens, mapa do céu e Doppler ([Satélites](https://github.com/fernandofatech/wavex-uv32-hacked/wiki/Manual-Satelites)) |
| GPS | fix, satélites, posição, altitude, velocidade, rumo e hora. <kbd>P2</kbd> digita a sua posição à mão |
| Compass | rumo do GPS (só aponta andando) |
| APRS | farol de posição APRS. <kbd>#</kbd> digita o indicativo, <kbd>P1</kbd> <kbd>P2</kbd> o SSID, <kbd>OK</kbd> manda agora, <kbd>▲</kbd> <kbd>▼</kbd> o intervalo. Transmite: só com licença e dentro das faixas |
| Waypoints | seis lugares salvos com distância e direção. <kbd>P2</kbd> salva onde você está |
| Sweep | varre uma faixa inteira e lista os sinais achados |

## Signals

| App | O que faz |
| --- | --- |
| S-meter | ponteiro grande com pico e dBm; <kbd>OK</kbd> guarda a leitura para comparar antenas |
| Hunt | caça à raposa: força de uma frequência em dBm, grande, com pico. **HX** bipe que sobe com o sinal (só com o silenciador aberto) |
| CW | **HX** treino de Morse com placar. <kbd>P1</kbd> manda `DE` e o seu indicativo, <kbd>P2</kbd> um `CQ`, como MCW (tom de 700 Hz em FM), só nas faixas permitidas |
| Text | mensagens curtas entre rádios com WaveX, com confirmação de entrega. Sem nada digitado, <kbd>OK</kbd> manda a sua posição |
| Pager | **HX** recebe mensagens POCSAG |
| DTMF | cada tecla manda o seu tom DTMF; mostra os dígitos ouvidos |

## Tools

| App | O que faz |
| --- | --- |
| Bands | **HX** leva o VFO para uma faixa brasileira, com modo e passo ([Canais e VFO](https://github.com/fernandofatech/wavex-uv32-hacked/wiki/Manual-Canais-e-vfo#escolher-a-faixa-app-bands-hx)) |
| Counter | lê a frequência (e o tom) de um rádio transmitindo perto; <kbd>OK</kbd> copia para o VFO |
| Timer | cronômetro (<kbd>OK</kbd>, <kbd>*</kbd> zera) e contagem regressiva (<kbd>#</kbd>, <kbd>▲</kbd> <kbd>▼</kbd> minutos) |
| Tools | registro do que foi ouvido, treino de Morse de ouvido, teste de antena, registradores do chip, checagem do rádio e o link com o site |
| SOS | **HX** farol de emergência, veja abaixo |

## SOS **HX**

Um farol de emergência: com o SOS ativo, o rádio manda a cada minuto um pacote APRS com a sua posição e o texto `SOS EMERGENCY - NEED HELP`, e a tela mostra a contagem e a posição. **Só arma se você apertar <kbd>OK</kbd> dentro do app.** Precisa do indicativo no APRS e de posição (GPS ou digitada). Ele transmite, dentro das faixas de radioamador. Use só numa emergência de verdade.

Os jogos do WaveX (Tetris, Pac-Man, Snake e Flappy) saíram da Hacked Edition para dar lugar ao Bands, ao CW e ao Pager.

---

Anterior: [Novidades da hx2](https://github.com/fernandofatech/wavex-uv32-hacked/wiki/Manual-Novidades-hx2) · Próxima: [Satélites](https://github.com/fernandofatech/wavex-uv32-hacked/wiki/Manual-Satelites)
