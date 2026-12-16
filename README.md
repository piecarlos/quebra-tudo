# QUEBRA-TUDO — Takedown Run

**[▶ Jogar no navegador](https://piecarlos.github.io/quebra-tudo/)**

Arcade de corrida com **aceleração automática**: o carro anda sozinho e você só dirige.
A fórmula é ganhar boost com risco e gastar boost com violência:

- 😱 **Raspão** — passar raspando no trânsito enche o boost
- 🌀 **Drift** — derrapar segurando o botão enche o boost
- ⚠️ **Contramão** — as duas faixas da esquerda pagam boost por segundo (e cobram caro no erro)
- 💥 **Takedown** — encostar de lado num rival com velocidade ou boost joga ele no muro: +4s, boost e combo
- 🚗 **Traffic check** — com boost ligado, bater no trânsito joga o carro longe em vez de te parar
- ⏱️ **Relógio** — 75 segundos; takedown e raspão na contramão devolvem tempo

## Controles

| Ação | Celular | Teclado |
|---|---|---|
| Dirigir | arrastar o dedo | ◀ ▶ ou A/D |
| Boost | segurar **BOOST** | Shift |
| Drift / freio | segurar **DRIFT** | Espaço |

## Técnico

Arquivo único (`index.html`, ~40 KB) com [Three.js](https://threejs.org/) via CDN.
Sem build, sem assets externos: cenário, carros, partículas e som são gerados por código.
Hospedado no GitHub Pages — quem usa GPU é o aparelho de quem joga.

Protótipo v1, feito pra brincar e testar a fórmula.
