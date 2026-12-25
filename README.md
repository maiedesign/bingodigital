# Bingo Digital

Globo de bingo em 3D para exibir em TV, projetor, computador ou celular. Funciona sem cadastro.

**Site:** https://maiedesign.github.io/bingodigital/

## O que faz

- Bingo de 1 a 75 (com as letras B-I-N-G-O) e de 1 a 90, sem repetir números
- Globo animado com quatro velocidades; clique no globo, no botão ou aperte espaço para sortear
- Narração em português, com pedras cantadas que podem ser editadas ou desligadas
- Painel de números, histórico, desfazer e conferência de cartelas
- Sorteio automático, efeitos sonoros e música
- Dez temas de festa e quatro cores lisas
- Modo apresentação em tela cheia
- Resultado em PDF e partidas anteriores

## Como usar

Abra o site, escolha o tema e a modalidade e clique em **Iniciar partida**.

| Atalho | Ação |
|---|---|
| Espaço | Sortear |
| P | Pausar ou continuar |
| R | Repetir o áudio |
| F | Modo apresentação |

As partidas ficam salvas apenas no navegador em que foram feitas. A página precisa de internet para carregar o globo, as fontes e o gerador de PDF. A voz padrão da narração é a "Google português do Brasil", disponível no Chrome para computador; nos outros navegadores, o bingo usa a melhor voz em português do aparelho.

## Desenvolvimento

O site inteiro está em `index.html`, sem etapa de build. Para rodar localmente:

```sh
python3 -m http.server 8000
```

Bibliotecas: [Three.js](https://threejs.org) 0.147, [jsPDF](https://github.com/parallax/jsPDF) 2.5.1 e ícones [Lucide](https://lucide.dev).

---

Desenvolvido por [Maiê® Design](https://maiedesign.com.br/)
