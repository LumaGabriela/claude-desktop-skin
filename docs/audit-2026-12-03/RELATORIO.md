# Auditoria visual: skin no Claude 18.19841.1 (2026-12-03)

Versão anterior em que a skin foi feita e testada: Claude 5.11492.5. Versão atual: **18.19841.1** (Electron 45.4.1).
Commit da skin avaliado: `457a552`. Tela: modo escuro, janela do Claude 1715×1767 pt.

Método: capturei a janela real com a skin desligada (`__cskinOff()`) e ligada (`apply-skin.sh`), nas mesmas regiões, e
medi a página com sondas (contagem de elementos, retângulos, e um teste de cada seletor do `skin.css`).
Das 372 regras de seletor do `skin.css`, **262 não encontram nenhum elemento** na página agora. Parte disso é normal
(menus, painéis e estados que não estão abertos, e classes `cskin-*` que a própria skin cria), mas a lista abaixo separa
o que é falha confirmada do que ainda precisa de teste.

Imagens (nesta pasta): `1-normal-full.png` x `2-skin-full.png` (tela inteira), `3`/`4` (topo do sidebar),
`6` (grupos no Claude normal) x `5` (o mesmo lugar com a skin: vazio), `7` x `8` (caixa de mensagem).

---

## Falhas confirmadas (vistas na tela e medidas)

### 1. Os grupos do sidebar não são reconhecidos: sem nome, sem cor, sem tag, sem seta, sem arrastar (causa raiz)
- **Normal:** cada projeto aparece como um bloco com o nome (`claude-desktop-skin`, `poc-sdd`…) e suas conversas (imagem 6).
- **Com a skin:** nenhum grupo recebe a marca `data-cskin-project` (0 de 5). Por isso somem a caixa colorida, a linha
  fina com o nome, o ponto de cor, a seta de recolher, as tags, o menu de cor e o arrasto dos grupos.
- **Causa:** o Claude 18 mudou o botão do nome do grupo. Antes era `button[class*="group/label"]`; agora é
  `button[data-group-toggle]` com o nome em `span[data-group-name]` (a classe virou `focus-visible:outline-hidden…`).
  `skin-ui.js` procura o botão antigo em `tagAll` e desiste de cada bloco.
- Os blocos em si continuam sendo os filhos de `[data-testid="sidebar-recents"]` (agora `div.df-sortable-section`,
  que envolve `div.group/section[data-group-section]`). A linha do grupo (`[class*="group/labelrow"]`) ainda existe.

### 2. Conversas do sidebar empilhadas e sobrepostas, e a lista toda "some" (regressão da grade nova, exposta pela falha 1)
- **Normal:** lista contínua de 1572 px de altura, com "Show more" e o rodapé embaixo.
- **Com a skin:** o contêiner da lista (`.df-recents-anchor`) fica com **235×3 px**, todos os grupos caem uns sobre
  os outros (linhas sobrepostas, texto ilegível) e o resto do sidebar fica vazio até o rodapé (imagens 4 e 5).
- **Causa:** a grade em colunas (`grid-auto-rows: 1px`) só funciona quando o JS dá a cada grupo coluna e altura. Sem a
  falha 1, nenhum grupo recebe isso e cada um vira uma linha de 1 px na mesma célula. Com as colunas CSS antigas isso
  só deixaria tudo em colunas; com a grade vira um defeito grave.

### 3. Botão de esconder o sidebar em cima do botão verde da janela (barra de título)
- **Normal:** os três botões da janela, depois o ícone do sidebar, com espaço entre eles (imagem 3).
- **Com a skin:** o ícone do sidebar (28×28 em x=68) sobrepõe o botão verde, e os botões Voltar/Avançar desaparecem
  (a skin os esconde, mas o Claude 18 reposicionou a barra) (imagem 4).
- **Causa:** a regra `aside.dframe-sidebar > .df-titlebar > div:has(> button[aria-label="Hide sidebar"])` não casa
  mais com nada. O botão agora é filho direto da barra de título, e as regras de espaço que a skin escreveu
  para a estrutura antiga não valem.

### 4. Itens fixados (Pinned) encostando na borda esquerda
- **Normal:** ícone `</>` com margem de cerca de 20 px (imagem 3).
- **Com a skin:** os ícones ficam colados na borda (0–5 px) e o texto começa mais à esquerda (imagem 4).
- **Causa:** `--df-row-px`/margens reduzidas pela skin deixaram de ter o mesmo efeito com a estrutura nova da linha
  (`div.hit-row` dentro de `[data-row]`). Não é a mesma falha 1: acontece também nos itens fixados, que não passam por `tagAll`.

### 5. Caixa de mensagem: os ajustes da skin não se aplicam
- O editor da caixa de mensagem não tem mais `.ProseMirror` nem `textarea` (0 de cada). O contêiner agora é
  `div.bg-surface-popover…` (antes `bg-surface-3 … rounded-composer`).
- Visualmente a caixa continua aceitável (imagem 8 x 7), mas **não funcionam**: o aviso de fim de resposta
  (`::after` na borda), o empilhamento de botões com texto longo (`data-cskin-tall`), o espaço à direita
  do texto e a altura máxima (`max-h-96`). Esses seletores casam com 0 elementos.

---

## Falhas prováveis (seletor não encontra nada; ainda não vistas na tela)

Precisam de um teste com o estado aberto (menu, painel, pergunta do Claude, conversa trabalhando) para confirmar.

| Área | Seletor que não casa mais | Efeito esperado |
|---|---|---|
| Sidebar | `.df-search-field`, `.static-composer-boot-fade > .shrink-0 > .contents` | a busca e os itens do topo (New, Artifacts, Customize) deixam de ser tratados; hoje o item "More" e a lista de navegação ficam ocultos pelo seletor `[data-testid="nav-pin-rows"]`, que ainda existe |
| Sidebar | `button[aria-label="Resize sidebar"]` | o Claude 18 usa `div[role=separator][aria-label="Resize sidebar"]`; a alça própria da skin (`.cskin-resize`) existe, mas a do app pode aparecer por baixo |
| Sidebar | `[data-testid="code-sidebar-feedback-button"]`, `[data-testid="sidebar"] > [data-segmented]` | botão de feedback e controle segmentado: sem efeito (podem ter sido removidos) |
| Sidebar | `[data-row][data-selected="open"]`, `[data-row][data-described]`, `.df-row-description`, `.df-family`, `.df-accordion-guide.df-family` | conversa aberta destacada, descrição, e a árvore de conversas aninhadas |
| Sidebar | `[data-row] [role="img"][aria-label="Unread response"] [data-cds="Pulse"]`, `[data-attention="working"]` | ponto de não lida e animação de "trabalhando" (estado: hoje não há conversa assim visível) |
| Sidebar | `[data-jump-hint-row] > kbd`, `.df-jump-hint` | dicas de atalho nas linhas |
| Conversa | `[data-cds="TurnStatus"] > [data-cds-row]`, `[data-cds="TurnStatusStep"] > [data-cds-row]` | linhas de ferramentas compactas (a linha "Running a command" já aparece menor, então parte ainda funciona) |
| Conversa | `.epitaxy-question-card` e `.epitaxy-answer-option` | cartões de pergunta compactos |
| Conversa | `.epitaxy-approval-card:has(.epitaxy-answer-option)` | cartão de aprovação compacto |
| Conversa | `[class*="ps-[var(--session-rail-band-start)]"]` | margem do modo largo |
| Barra superior | `.epitaxy-titlebar span:has(> button[aria-haspopup="menu"][class*="h-[20px]"]…)` | ajuste do menu de modelo |
| Painéis | `[data-tile-host="plugin"] …` (vários) | painéis de plugin (Branches, etc.): não há nenhum aberto agora |
| Geral | `.epitaxy-root[class*="--preview-card-min-w:440px"]` | cartão de pré-visualização |

Os seletores de menus e janelinhas da própria skin (`#cskin-palette`, `.cskin-order-*`, `#cskin-settings`…) aparecem
na lista de "não casa" só porque o menu está fechado; não é falha.

---

## O que continua funcionando (conferido na tela)
- Fontes menores e linhas mais compactas das conversas do sidebar; rodapé com o nome e os botões A / A.
- Botões extras na barra superior (novo, busca, relógio) e o botão ↔ de largura da conversa.
- Barra de ações das mensagens sempre visível (cópia, compartilhar, fixar, ler em voz alta e "há 2 semanas").
- Linha de status das ferramentas ("Running a command") compacta.
- Cores e fundo gerais da conversa e do painel de arquivos iguais ao Claude normal.

## Ordem sugerida de correção
1. **Falha 1** (reconhecer o grupo pelo `data-group-toggle` / `[data-group-name]`): conserta cor, nome, tag, seta, menu e arrasto.
2. **Falha 2**: com a 1 resolvida some; mesmo assim, deixar a grade tolerante (não aplicar `display: grid` enquanto
   nenhum grupo tiver sido posicionado pelo JS).
3. **Falha 3** (barra de título): refazer o deslocamento dos botões da janela para a estrutura nova.
4. **Falha 4** (itens fixados) e **5** (caixa de mensagem).
5. Passar pela tabela de falhas prováveis, abrindo cada estado.

Não testado: modo claro, janela estreita, painéis de plugin, e o arrasto de grupos (depende da falha 1).

---

## Correções aplicadas depois da auditoria (2026-12-03)

Verificadas na tela do Claude 18.19841.1, modo escuro.

| # | Falha | O que foi feito |
|---|---|---|
| 1 | Grupos não reconhecidos | `tagAll` agora acha o botão por `button[data-group-toggle]` e lê o nome em `[data-group-name]`; o CSS da linha do grupo trata o `h3` que envolve o botão. Voltaram nome, cor, caixa, tag, seta, menu e arrasto. |
| 2 | Lista empilhada | A grade só liga com `data-cskin-grid`, que o JS põe depois de posicionar os grupos. Sem grupos reconhecidos a lista fica numa coluna normal. |
| 3 | Barra de título | A regra que esconde "Hide sidebar" usa `:has(button[…])` em vez de `:has(> button[…])` (o botão agora vem dentro de divs `display: contents`). |
| 4 | Itens fixados | `--df-row-px: 7px` e margem de 4 px embaixo em `[data-testid="sidebar-pinned"]`. |
| 5 | Caixa de mensagem | `.ProseMirror` virou `[data-cds="Editor"]` (no CSS e no JS), `max-h-96` virou `.epitaxy-prompt-input`, `bg-surface-3` virou `rounded-composer` + `bg-surface-*`. A posição do texto-guia foi reajustada (`top: 1px`). |
| 6 | **Cores (nova, achada depois)** | O Claude 18 removeu as variáveis `--text-000…500`, `--bg-000`, `--bg-100` e `--accent-brand`. Cada linha, cinza, destaque e borda feitos com `hsl(var(--text-500) / .2)` ficava inválido. A skin agora as recria a partir de `--cds-text-primary`, `--cds-surface-*` e `--cds-fill-brand` (`setThemeVars` em `skin-ui.js`) e atualiza quando o app troca de claro para escuro. |
| – | Árvore de conversas aninhadas | `.df-family` não existe mais; os seletores passaram a usar `.df-accordion-guide`. As linhas da árvore voltaram. |

Ainda não verificado: modo claro, caixa de mensagem com texto longo (botões empilhados), arrasto de grupos depois das
correções, e a tabela de "falhas prováveis" acima (cartões de pergunta, painéis de plugin, linhas de ferramentas).
Variáveis que o app ainda usava e sumiram sem substituto conhecido: `--session-rail-band-start`, `--session-rail-end`,
`--session-rail-w`, `--chat-column-gutter-start`, `--cmp-*` (afetam o modo de conversa larga e partes da caixa de mensagem).
