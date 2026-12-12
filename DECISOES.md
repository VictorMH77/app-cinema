# DECISOES.md

## 2026-12-12 — Página de Tokens no Figma (LUMO-DS)

### 1. Estrutura dos frames na página de Tokens
- **Decisão:** Criar 3 frames top-level (`Cores`, `Tipografia` e `Radius`) espelhando os 3 prefixos raiz da collection `Tokens`, com subgrupos organizados e cards individuais dedicados a cada um dos 41 tokens.
- **Motivo:** Mantém o canvas organizado e legível sem pulverizar em 41 frames soltos, preservando a correspondência direta com a arquitetura de Variables.

### 2. Nome e posição da nova página
- **Decisão:** Nomear a nova página como `Tokens` e posicioná-la logo após `Principios` (antes de `Espaçamentos / Grid / Radius`), sem alterar nem apagar páginas existentes.
- **Motivo:** Posiciona os tokens como fundação central antes das páginas específicas do Design System e respeita a regra de não apagar/renomear o que já existe.

### 3. Inversão entre `color/brand/primary/dark` e `darkest`
- **Decisão:** Corrigir os valores nas Variables do Figma antes de documentar: `color/brand/primary/darkest` = `#1F1650` e `color/brand/primary/dark` = `#3B25AE`.
- **Motivo:** Os valores estavam invertidos em luminosidade (`dark` estava mais escuro que `darkest`), divergindo do padrão das demais escalas (`brand/secondary` e `neutral`).

### 4. Tokens `font/size/*` cadastrados como `STRING`
- **Decisão:** Não alterar as variables `font/size/*` agora; documentar o valor atual (`STRING` `"xxs"`..`"xxl"`) exibindo ao lado a escala em pixels da página `Tipografia` (`12px`, `14px`, `16px`, `24px`, `32px`, `48px`, `64px`) com uma tag/aviso indicando que o tipo está como `STRING`.
- **Motivo:** Preserva as variables existentes até revisão dedicada de tipografia, mantendo visibilidade da pendência e referência prática em px.

### 5. Tema visual da página `Tokens`
- **Decisão:** Usar tema híbrido — cabeçalho dark alinhado à identidade Lumo (`color/neutral/darkest`, `color/brand/primary/principal`, `color/neutral/lightest`) e área de especificações em fundo claro (`color/neutral/lightest`), com todos os elementos vinculados aos tokens da collection e contraste mínimo ≥ 4,5:1.
- **Motivo:** Une a identidade visual de cinema da Lumo no topo com máxima legibilidade técnica nos cards de especificação.

### 6. Nível de detalhe dos cards de token
- **Decisão:** Spec completa de Design System: preview visual vinculado à variable (quando o tipo permitir), path da variable, sintaxe de código (`$token-name`), valor resolvido (HEX / peso / px) e razão de contraste WCAG nas cores.
- **Motivo:** Facilita a consulta por design e engenharia e garante verificação direta do critério de contraste mínimo (4,5:1 / 3:1) definido no `AGENTS.md`.

### 7. Ritmo de entrega
- **Decisão:** Entregar uma peça por vez com aprovação entre etapas: (1) correção de `brand/primary` + página `Tokens` + frame `Cores`, (2) frame `Tipografia`, (3) frame `Radius`.
- **Motivo:** Segue a regra de trabalho do `AGENTS.md` (*"Faça uma peça por vez e espere meu OK para seguir"*).

## 2026-12-12 — Variables de Spacing (múltiplos de 8)

### 8. Escala e nomenclatura de `spacing/*`
- **Decisão:** Criar 7 variables `FLOAT` na collection `Tokens` usando t-shirt sizing e múltiplos puros de 8:
  - `spacing/xxs` = `8px`
  - `spacing/xs` = `16px`
  - `spacing/sm` = `24px`
  - `spacing/md` = `32px`
  - `spacing/lg` = `40px`
  - `spacing/xl` = `48px`
  - `spacing/xxl` = `64px`
- **Motivo:** Mantém consistência de nomenclatura com `font/size/*` (`xxs`–`xxl`) e `radius/*`, segue grade base de 8px adequada ao app mobile Lumo e configura scope `GAP` + code syntax (WEB/ANDROID/iOS).
- **Entrega:** Uma peça por vez — criar as Variables agora e aguardar OK para construir o frame `Spacing` na página `Tokens`.

## 2026-12-12 — Colaboração e Versionamento no Figma

### 9. Regra de colaboração e detecção de inconsistências
- **Decisão:** Como há outra pessoa editando o arquivo `LUMO-DS` em paralelo, sempre checar o estado atual antes de modificar e questionar o usuário antes de alterar qualquer divergência encontrada.
- **Motivo:** Evitar sobrescrever ou conflitar com alterações feitas por outro colaborador.

### 10. Logs de versionamento no Figma
- **Decisão:** Manter um frame `Changelog` na página `Versionamento` (`9:2`) documentando de forma direta todas as alterações realizadas no Design System.
- **Motivo:** Dar rastreabilidade rápida e visível para todas as pessoas trabalhando no arquivo.

### 11. Padrão de autor no Changelog
- **Decisão:** Incluir sempre a linha `Autor: Victor Heringer` (`JetBrains Mono Regular 12px`, `color/neutral/light`) logo abaixo da data em `Version Meta` de cada entrada criada por nós no `Changelog`, seguindo o padrão definido em `v0.1.4` por Henrique Constancio.
- **Motivo:** Identificar rapidamente quem fez cada mudança em um arquivo editado por múltiplas pessoas.

### 12. Unificação dos frames de Cores (`v0.1.6`)
- **Decisão:** Consolidar `Cores` (`59:5`) e `Cores · Alinhamento (Henrique Constancio)` (`85:4`) em um único frame oficial `Cores` (`59:5`), priorizando os dados mais atualizados (`color/neutral/lightest` = `#F8F8FF`, WCAG recalculado contra claro `#F8F8FF` e escuro `#17171E`, e código `$color-neutral-principal` em `color/neutral/medium`) e removendo o frame duplicado `85:4`.
- **Motivo:** Evitar duplicidade de pranchas de cores na página `Tokens` e manter uma única fonte visual de verdade combinando o padrão original e as atualizações do Henrique.

## 2026-12-12 — Criação do DESIGN.md (formato Google Labs)

### 13. Estrutura e regras de marca no `DESIGN.md`
- **Decisão:** Criar [DESIGN.md](file:///Users/labmac/.gemini/antigravity/scratch/meu-app/DESIGN.md) no formato aberto do Google Labs (`github.com/google-labs-code/design.md`), com YAML frontmatter no topo contendo os tokens oficiais da collection `Tokens` do Figma (preservando exatamente os nomes) e regras de uso em texto nas seções `Overview`, `Colors`, `Typography`, `Layout`, `Shapes`, `Components` e `Do's and Don'ts` (omitindo `Elevation` por não possuir tokens/conteúdo).
- **Motivo:** Estabelecer a fonte única de verdade visual e de regras de uso do app Lumo para design e IA, marcando explicitamente como `[DEFINIR]` tudo o que ainda não foi fechado.
- **Principais definições fechadas:**
  - **Marca:** Imersivo, Ágil, Moderno; nunca poluído/promocional, burocrático/corporativo, datado/genérico ou frio/impessoal.
  - **Superfícies:** Dark-first (`color/neutral/darkest` fundo, `dark` cards, `medium` bordas/divisores); proibido feedback decorativo/CTA, brand principal como fundo inteiro e `lightest` como fundo principal de tela.
  - **Tipografia:** Display (`xl` Bold 115%), H1 (`lg` Bold 120%), H2 (`md` SemiBold 125%), H3 (`sm` Bold 130%), Body (`sm` Regular 150%), Body Small (`xs` Regular 145%), Caption (`xxs` Medium 140%), Botão (`sm` Bold 100%/AUTO).
  - **Componentes:** Botão (`radius/md`, padding `xs × sm`, gap `xxs`); Campo (`radius/sm`, padding `xs × xs`, gap `xxs`); Card (`radius/sm`, padding `xs`, gap `xxs` ou `xs`).

### 14. Unificação oficial do `DESIGN.md` do grupo (`v0.2.0`)
- **Decisão:** Unificar o `DESIGN.md` gerado por outro membro do grupo (`Downloads/DESIGN.md`) com o nosso em um padrão único oficial salvo em [DESIGN.md](file:///Users/labmac/.gemini/antigravity/scratch/meu-app/DESIGN.md):
  - `$color-neutral-lightest`: `#F8F8FF` (alinhado ao Figma `v0.1.6`) e referência WCAG atualizada contra `#F8F8FF` e `#17171E`.
  - Chaves no YAML em sintaxe de código (`$color-...`, `$spacing-...`, `$radius-...`), mantendo a coluna de Variable do Figma nas tabelas.
  - Plataforma: **app mobile e web**; público-alvo: **público assíduo (>1×/mês)**.
  - 3 adjetivos unificados: **Imersivo, Ágil e Inovador** (incorporando rápido/intuitivo e moderno).
  - Raio de Campo (Input): **`$radius-md` (`90px`, cápsula)**; Botão: **`$radius-md` (`90px`, pill)**; Card/Modais/Painéis: **`$radius-sm` (`30px`)**.
  - Tema **dark-first** explícito (proibindo `$color-neutral-lightest` como fundo principal de telas).
  - Bloco `typography:` no YAML com os 8 estilos compostos (`display`, `h1`–`h3`, `body`, `body-small`, `caption`, `button`).
- **Motivo:** Garantir uma única fonte de verdade consistente para todo o grupo e para agentes de IA, eliminando divergências entre versões.

## 2026-12-12 — Componente Button (referência Carbon + padrão LUMO)

### 15. Arquitetura, variantes, estados e tokens do `Button`
- **Decisão:** Construir o componente `Button` na nova página `Components` do `LUMO-DS` com base nas diretrizes do Carbon Design System adaptadas ao padrão LUMO:
  - **4 variantes:** `Primary`, `Secondary` (contornado/outline sobre dark-first), `Ghost` e `Danger`.
  - **6 estados:** `Enabled`, `Hover`, `Active`, `Focus`, `Disabled` e `Loading` (`4 × 6 = 24` variantes no `COMPONENT_SET`).
  - **Tamanho e anatomia:** tamanho único `Default` (altura ≥ 48px, garantindo área de toque mobile/web) com `padding` vertical `spacing/xs` (`16px`), horizontal `spacing/sm` (`24px`), `gap` `spacing/xxs` (`8px`), raio `radius/md` (`90px`), Text Style `button` (`Manrope Bold 16px`) e Component Properties `Label` (`TEXT`), `Show Leading Icon` (`BOOLEAN`) e `Show Trailing Icon` (`BOOLEAN`, ícones 16×16px vinculados a `spacing/xs`).
  - **Tokens semânticos:** criar collection `components` com aliases (`VARIABLE_ALIAS`) apontando para a collection `Tokens` existente (sem criar novos tokens primitivos em `Tokens`; espessura de borda `1px`/`2px` mantida como geometria fixa estrutural e `Danger` resolvido com `feedback/negative/principal` + `dark` garantindo WCAG ≥ 4,5:1 em todos os estados ativos).
- **Motivo:** Manter estrita fidelidade aos tokens existentes do `DESIGN.md`, garantir contraste WCAG AA/AAA em todos os estados ativos e área de toque ≥ 48px, sem inflar a matriz de variantes.


## 2026-12-12 — Stack Flutter e Fluxo de Colaboração em Equipe

### 16. Stack técnica, repositório oficial e padronização para múltiplos agentes Antigravity
- **Decisão:** Adotar **Flutter** como stack oficial do app LUMO (mobile e web) e centralizar o projeto no repositório GitHub `https://github.com/VictorMH77/app-cinema.git`, versionando na raiz os documentos de verdade (`AGENTS.md`, `DESIGN.md`, `DECISOES.md`, `README.md`, `TODO.md`), o template de PR (`.github/pull_request_template.md`) e skills compartilhadas em `.agents/skills/` (`criar-tela-lumo` e `revisar-pr-lumo`).
- **Motivo:** Permitir que todos os integrantes do grupo trabalhem em paralelo cada um com seu próprio Antigravity mantendo consistência visual, técnica e de processo — herdando automaticamente as mesmas regras, tokens e checklists via Git, com isolamento por branches de feature (`feat/*`) após a fundação comum na `main`.

### 17. Responsável pelo Design System, fundação Flutter e ordem de trabalho
- **Decisão:** Victor Heringer será o responsável (guardião) pelo Design System (`LUMO-DS` no Figma + `DESIGN.md`) e pela construção da fundação técnica inicial em Flutter (`lib/core/`). A divisão das features entre os integrantes do grupo será definida após a conclusão do Design System.
- **Motivo:** Centralizar a governança do Design System e da base técnica evita divergências visuais e estruturais enquanto a fundação está sendo criada, garantindo que o grupo receba uma base pronta e consistente antes de paralelizar o desenvolvimento das telas.
