# 🎭 CharForge — Criador de personagens pixel art para jogos

![HTML](https://img.shields.io/badge/HTML-5-orange) ![CSS](https://img.shields.io/badge/CSS-3-blue) ![JS](https://img.shields.io/badge/JS-puro-yellow) ![zero dependências](https://img.shields.io/badge/dependências-zero-brightgreen) ![pt-BR](https://img.shields.io/badge/idioma-pt--BR-green)

Monte personagens pixel art por partes — cabelo, pele, olhos, roupa e acessório — veja andando na hora e exporte a folha de sprites pronta para o seu jogo. Sem instalar nada, sem servidor.

![Demonstração](assets/demo.gif)

## ✨ O que ele faz

- **Montador de personagem** — personagem desenhado por código em grade 32×32, no estilo pixel art da Lia: 5 estilos de cabelo (longo, curto, rabo de cavalo, coque, franja), 8 cores de cabelo, 4 tons de pele, 5 cores de olhos, 4 tipos de roupa (vestido, manto, túnica, armadura leve) com cor principal e secundária, e 6 acessórios (laço, chapéu, óculos, espada nas costas, coroa ou nenhum).
- **Prévia ao vivo animada** — o personagem anda (ciclo de 4 frames, pernas e braços se mexendo) ou fica parado (com piscar), de frente, de lado ou de costas, com velocidade de 1 a 12 fps e pausa.
- **Tira de frames** — os 6 frames da animação (parado 2 + andando 4) sempre visíveis para conferir o ciclo.
- **4 presets** — Lia, Yume, Tatsuya e Lari: montagens prontas inspiradas nos personagens dela, feitas com as partes do editor.
- **Aleatório e Padrão** — gere um personagem inteiro com um clique ou volte à Lia.
- **Biblioteca** — salve personagens com nome no navegador, com autosave de tudo o que você mexe.
- **Exportar** — folha de sprites em PNG (3 direções × 6 frames, cada sprite 32×32) e JSON com a configuração do personagem para importar de volta.
- **Lia de mascote** — o sprite 16×16 dela no cabeçalho.

## 🚀 Como usar

1. Abra o site (ou o `index.html` direto no navegador — não precisa de servidor)
2. A Lia já abre montada e andando — troque o cabelo, a roupa ou o acessório e veja mudar na hora
3. Use **Frente / Lado / Costas** para ver as três direções e **Andando / Parado** para trocar a animação
4. Salve com um nome na biblioteca ou exporte a folha em PNG ou o JSON

![Editor com a Lia montada](assets/print-editor.png)
![Animação de andar, de lado](assets/print-animacao.png)

## ⌨️ Atalhos

| Ação | O que faz |
|---|---|
| Clique num preset | Aplica um personagem pronto (Lia, Yume, Tatsuya ou Lari) |
| 🎲 Aleatório | Gera um personagem inteiro |
| Frente / Lado / Costas | Troca a direção da prévia |
| Andando / Parado | Troca a animação (andar tem 4 frames, parado pisca) |
| ⏸ Pausar | Congela a animação no frame atual |

## 🛠️ Como funciona

- **Arquivo único** (`index.html`), HTML + CSS + JS puro, **zero dependências**
- Cada personagem é uma configuração (`{name, hair, hairColor, skin, eye, outfit, outfitColor, outfitColor2, accessory}`) e uma função desenha os retângulos de cada parte num canvas 32×32, por direção e por frame — pernas e braços alternam a cada frame do andar, e o olho fecha no segundo frame do parado
- A folha PNG tem 192×96 px: 3 linhas (frente, lado, costas) × 6 colunas (parado 2 + andando 4), cada sprite 32×32, com fundo transparente
- O JSON exportado tem o formato próprio do CharForge: `{app, version, name, config}`
- Personagens salvos e autosave vivem em `localStorage` (`charforge_saved_v1` e `charforge_current_v1`)
- Nada é enviado para servidor nenhum — tudo acontece no seu navegador

## ✅ Verificação

Testado com Playwright + headless Chromium, **26/26 verificações, zero erros de JS**:

- mascote Lia desenhado (166 pixels opacos) e prévia inicial com 334 pixels opacos;
- trocar cada parte muda o desenho (cabelo, cor do cabelo, pele, olhos, roupa, cor secundária, acessório);
- animação de andar cicla 3 frames distintos em 4 (os dois neutros se repetem, como no ciclo real) e o parado pisca (frames 0 e 1 diferem);
- lado e costas diferem da frente; presets Lia/Yume/Tatsuya/Lari aplicam configurações diferentes; aleatório muda; padrão volta à Lia;
- **folha PNG exportada é válida** — 192×96 px, 5.534 pixels opacos, download real confirmado;
- JSON exportado/importado em round-trip, JSON inválido rejeitado sem alterar nada;
- salvar na biblioteca + reload mantém o personagem e o autosave; velocidade e pausa funcionam.

Prints e GIF acima são capturas reais do app rodando.

## ⚠️ Limites honestos

- Os personagens são **desenhados por código**, não os sprites originais da Lia — servem para montar e visualizar personagens no mesmo estilo, não para substituir a arte dela.
- A folha PNG é o **formato próprio do CharForge** (3 direções × 6 frames, 32×32 cada) — para usar numa engine é preciso fatiar a folha.
- A animação de andar é um ciclo simples de 4 frames (pernas e braços alternam); não há frames de ataque, pulo ou expressões.
- Personagens salvos e autosave vivem **só nesse navegador** (localStorage) — trocar de navegador ou limpar os dados apaga tudo. Use o JSON para guardar.
- Os retratos dos presets são montagens com as partes do editor — não são os sprites originais dos personagens.

## 💜 Feito com

CharForge é parte da família Forge — feito para o fluxo de pixel art e música do Lia Adventure, junto com o [BeatForge](https://allyxzs.github.io/beatforge/) (beat maker), o [PixelForge](https://allyxzs.github.io/pixelforge/) (editor de pixel art), o [PaletteForge](https://allyxzs.github.io/paletteforge/) (extrator de paletas), o [TileForge](https://allyxzs.github.io/tileforge/) (mapas em tiles), o [SfxForge](https://allyxzs.github.io/sfxforge/) (efeitos sonoros), o [StoryForge](https://allyxzs.github.io/storyforge/) (diálogos) e o [PianoMagic](https://allyxzs.github.io/pianomagic/).

Feito com ♥ e JavaScript puro — seus personagens nunca saem do seu navegador.
