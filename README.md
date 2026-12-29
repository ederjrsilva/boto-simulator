# Boto Simulator — Simulador de Boto Cor-de-Rosa

Jogo web em que o jogador nada como um boto cor-de-rosa por um rio amazônico explorável, com encontro das águas, saltos, sons de boto, pescadores como inimigos e a trilha "O Encanto do Boto". Tem Modo Livre e Modo História (Prólogo narrado), transformação em homem de branco, ciclo dia/noite e suporte a teclado, toque e controle Xbox.

## Como rodar

Sirva a pasta com qualquer servidor estático e abra `index.html`, por exemplo:

```bash
python3 -m http.server 8000
# abra http://localhost:8000
```

Também funciona publicado como site estático (ex.: GitHub Pages), mantendo a estrutura:

```text
index.html
assets/three.min.js
assets/boto-cor-de-rosa.glb
assets/o-encanto-do-boto.mp3
assets/menu-fundo.webp
assets/o-encanto-do-boto-instrumental.mp3
assets/narracao/prologo-*.mp3 (19 arquivos)
```

## Tecnologia

- HTML5 + CSS3 + JavaScript puro
- Three.js sobre WebGL (cópia local em `assets/three.min.js`, sem CDN)
- GLSL para céu e água
- Canvas 2D para minimapa e texturas geradas por código
- Web Audio API para sons do boto, splash e ambiente do rio
