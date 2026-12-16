# Convite de casamento digital · tema fantasia medieval

Convite de casamento em uma página, feito para um casal fã de fantasia. Em vez de um PDF no WhatsApp, o convidado recebe uma experiência.

🔗 **Ver online:** [tyagoanderson27.github.io/convite-casamento/?vitrine](https://tyagoanderson27.github.io/convite-casamento/?vitrine)

![Prévia do convite](docs/capa.jpg)

## O que o convite faz

- **Envelope que se abre:** o convidado quebra o selo de cera, a aba se abre e a carta sobe com os nomes do casal.
- **Anel de ouro em 3D (WebGL):** desenhado com *raymarching* direto na GPU, com os nomes gravados em escrita élfica (Tengwar), que brilham como metal em brasa quando o cursor passa por cima.
- **Moldura de espadas em SVG:** duas espadas élficas desenhadas em código, uma com brilho azul animado.
- **Contagem regressiva** até o dia do casamento.
- **Mapa da jornada** que se desenha conforme a rolagem.
- **Confirmação de presença** que abre o WhatsApp com a mensagem pronta.
- **Modo vitrine (`?vitrine`)** que esconde a foto do casal, para mostrar o projeto no portfólio.
- Funciona no celular e respeita quem prefere menos movimento (`prefers-reduced-motion`).

## Tecnologias

- HTML, CSS e JavaScript puro, em um único `index.html`
- WebGL (shader de *raymarching* para o anel)
- SVG para as espadas, o selo e o mapa
- Fonte Tengwar embutida via `@font-face`

## Como personalizar

Data, nomes e número do WhatsApp ficam no objeto `CONFIG`, no fim do `index.html`.

## Créditos

Fonte Alcarin Tengwar, de Toshi Omagari, sob a SIL Open Font License 1.1 (ver `fonts/OFL.txt`).
