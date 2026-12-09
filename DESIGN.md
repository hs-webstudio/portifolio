# DESIGN.md — Heitor Senigalia

Direção "Capricho": fundo claro e quente, atitude no título, acabamento de produto e detalhes feitos à mão.
Referências: FARM Rio (cores quentes, itálico), Vans (atitude, títulos firmes), Adobe (trabalho real em destaque).

## Cor
| Token | Valor | Papel |
|---|---|---|
| `--areia` | #FBF7F1 | Fundo principal |
| `--areia-2` | #F1E9DD | Fundo de seção alternada, chips, cartões secundários |
| `--linha` | #D8D0C2 | Bordas e divisórias (tracejadas em rodapés de seção) |
| `--tinta` | #1B1A17 | Texto principal, botão escuro, seção de contato |
| `--tinta-2` | #4A4740 | Texto corrido |
| `--tinta-3` | #6E695F | Legendas, rótulos mono (contraste ≥ 4.5:1 em areia) |
| `--terracota` | #B8431F | Ação principal (botões e links) |
| `--terracota-vivo` | #C9502A | Itálico dos títulos e sublinhado desenhado (só texto grande/decoração) |
| `--mata` | #1F4D3A | Bloco de destaque (vitrine, seção SST Smart) |
| `--folha` | #7FA37E | Ilustração de folhas, bordas sobre mata |
| `--creme` | #F4EBDD | Texto sobre mata |
| `--sol` | #F2B84B | Selo, anotações e botões sobre fundo escuro |

Regra: uma ação principal por tela (terracota no claro, sol no escuro).

## Tipografia
- **Bricolage Grotesque 800** — títulos, tracking −0.03 a −0.045em.
- **Fraunces itálico 400** — a palavra que carrega emoção no título (`em.it`), sempre em terracota/sol.
- **Figtree 400–600** — texto corrido, 17–21px, linha 1.55–1.6.
- **Caveat** — só anotações manuscritas curtas (setas, "comece por aqui").
- **JetBrains Mono 500** — rótulos numerados (01 · …), etiquetas, coordenadas, caixa alta, tracking 0.08–0.12em.

Escala: 12 / 15 / 17 / 19–21 / 28 / 36–58 (h2) / 46–78 (h1).

## Espaço e forma
- Largura máx. 1180px; margens laterais max(5vw, 20px).
- Seções: padding vertical clamp(64px, 9vw, 120px).
- Raios: 999px (botões, chips), 18px (cartões), 28px (blocos e projetos), 12px (janelas de navegador).
- Sombra única para telas: `0 24px 50px -20px #0009`.

## Componentes
- **Botões**: pílula 52px (44px em cartões). `btn-cheio` (terracota), `btn-linha` (borda tinta), `btn-escuro`. Hover sobe 2px; foco com contorno sol.
- **Janela de navegador**: barra 22px com bolinhas terracota/sol/folha e nome do projeto em mono.
- **Cartão de projeto**: número `P·0X`, etiquetas (com "● No ar"), Problema / O que fiz, links para site e código.
- **Selo circular**: texto em anel "PENSADO EM FLORIPA • FEITO COM CAPRICHO •" girando devagar.

## Detalhes de assinatura
Sublinhado desenhado à mão no itálico do título, nota de rodapé com asterisco, anotações em Caveat, marcas de corte nos cantos da vitrine, coordenadas de Florianópolis, seções numeradas 01–05.

## Imagens
Só telas reais dos projetos. Nada de imagem ilustrativa ou de banco. Ícones em traço (stroke 2), sem emoji.
