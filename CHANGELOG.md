# Changelog — CharForge

Todas as mudanças notáveis deste projeto são registradas aqui, em pt-BR.
O formato segue o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/).

> Registro retrospectivo da versão atual a partir do `README.md`: o README não
> traz selo de versão nem data de lançamento — o número 1.0.0 abaixo é o que o
> próprio `index.html` declara no JSON exportado (`version: "1.0.0"`), e
> nenhuma data é inventada aqui.

## [Não publicado]

### Acessibilidade

- Foco visível ao navegar por teclado (`:focus-visible` com contorno de 3px),
  para deixar claro qual controle está selecionado sem usar o mouse.

## [1.0.0]

### Adicionado

- Montador de personagem pixel art em grade 32×32 desenhado por código:
  5 estilos e 8 cores de cabelo, 4 tons de pele, 5 cores de olhos, 4 tipos de
  roupa com cor principal e secundária e 6 acessórios.
- Prévia ao vivo animada: andando (ciclo de 4 frames) ou parado (com piscar),
  de frente, de lado ou de costas, de 1 a 12 fps, com pausa.
- Tira com os 6 frames da animação (parado 2 + andando 4) sempre visível.
- Presets Lia, Yume, Tatsuya e Lari, além de Aleatório e Padrão.
- Biblioteca de personagens salvos com nome no navegador, com autosave.
- Exportar folha de sprites em PNG (3 direções × 6 frames de 32×32) e JSON
  com a configuração do personagem para importar de volta.
- Lia de mascote (sprite 16×16) no cabeçalho.
- Sem instalar nada e sem servidor: tudo roda no navegador.

### Verificação registrada no README

- Playwright + headless Chromium: 26/26 verificações, zero erros de JS.
