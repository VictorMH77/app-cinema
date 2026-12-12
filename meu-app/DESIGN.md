---
version: "0.2.0"
name: "LUMO"
description: "Sistema white label (app mobile e web) para redes de cinemas que não têm um app estruturado, voltado ao público assíduo. Visual imersivo, ágil e inovador em experiência dark-first."
omitted:
  - elevation

colors:
  $color-brand-primary-darkest: "#1F1650"
  $color-brand-primary-dark: "#3B25AE"
  $color-brand-primary-principal: "#5E50FF"
  $color-brand-primary-light: "#9CA3FF"
  $color-brand-primary-lightest: "#DDE1FF"
  $color-brand-secondary-darkest: "#360B6A"
  $color-brand-secondary-dark: "#6A18BF"
  $color-brand-secondary-principal: "#974FFF"
  $color-brand-secondary-light: "#C9B1FF"
  $color-brand-secondary-lightest: "#EFE8FF"
  $color-neutral-darkest: "#17171E"
  $color-neutral-dark: "#20202A"
  $color-neutral-medium: "#38364D"
  $color-neutral-light: "#727084"
  $color-neutral-lightest: "#F8F8FF"
  $color-feedback-positive-principal: "#4FFFA1"
  $color-feedback-positive-dark: "#052F19"
  $color-feedback-negative-principal: "#FF5F4F"
  $color-feedback-negative-dark: "#67251E"
  $color-feedback-warning-principal: "#FFE44F"
  $color-feedback-warning-darkest: "#6F5E03"

typography:
  display:
    fontFamily: "Manrope"
    fontSize: "48px"
    fontWeight: 700
    lineHeight: "115%"
  h1:
    fontFamily: "Manrope"
    fontSize: "32px"
    fontWeight: 700
    lineHeight: "120%"
  h2:
    fontFamily: "Manrope"
    fontSize: "24px"
    fontWeight: 600
    lineHeight: "125%"
  h3:
    fontFamily: "Manrope"
    fontSize: "16px"
    fontWeight: 700
    lineHeight: "130%"
  body:
    fontFamily: "Manrope"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: "150%"
  body-small:
    fontFamily: "Manrope"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: "145%"
  caption:
    fontFamily: "Manrope"
    fontSize: "12px"
    fontWeight: 500
    lineHeight: "140%"
  button:
    fontFamily: "Manrope"
    fontSize: "16px"
    fontWeight: 700
    lineHeight: "100%"

spacing:
  $spacing-xxs: "8px"
  $spacing-xs: "16px"
  $spacing-sm: "24px"
  $spacing-md: "32px"
  $spacing-lg: "40px"
  $spacing-xl: "48px"
  $spacing-xxl: "64px"

rounded:
  $radius-sm: "30px"
  $radius-md: "90px"
---

# LUMO — Design System

## Overview

O **LUMO** é um sistema **white label para redes de cinemas** que não têm um app estruturado, disponível em **app mobile e web**, projetado para o **público assíduo que frequenta o cinema mais de uma vez por mês**.

### O que o produto faz
- Consulta de programação, horários, salas e formatos (IMAX, 3D, legendado/dublado).
- Compra rápida de ingressos com mapa interativo de assentos.
- Ingresso digital (QR Code) e histórico/minhas sessões.
- Clube de fidelidade, pontos, benefícios e descontos para frequentadores assíduos.
- Compra antecipada de bomboniere e combos de pipoca/bebida (snacks).
- Personalização white label (cada rede de cinema aplica sua marca sobre a mesma plataforma).

### Personalidade da marca
- **Três adjetivos:**
  - **Imersivo:** clima de sala de cinema, foco total no filme.
  - **Ágil:** rápido e intuitivo, sem fricção para quem compra com frequência.
  - **Inovador:** moderno, contemporâneo e tecnológico.
- **Nunca pode parecer:**
  - Datado, antigo ou genérico (cara de sistema antigo de bilheteria).
  - Poluído ou promocional demais (cara de panfleto/varejo cheio de banners gritantes).
  - Burocrático ou corporativo (cara de app de banco ou formulário travado).
  - Frio ou impessoal (sem conexão com a experiência de cinema).

---

## Colors

Paleta de **21 tokens** vinculados à collection `Tokens` (`Mode 1`) no Figma `LUMO-DS`, com contraste WCAG validado contra `$color-neutral-lightest` (`#F8F8FF`) e `$color-neutral-darkest` (`#17171E`).

### Onde cada cor é usada
- **Superfícies dark-first (`Neutral`):**
  - `$color-neutral-darkest` (`color/neutral/darkest` · `#17171E`): fundo principal da tela.
  - `$color-neutral-dark` (`color/neutral/dark` · `#20202A`): cards e superfícies elevadas.
  - `$color-neutral-medium` (`color/neutral/medium` · `#38364D`, referenciada também como `$color-neutral-principal` na prancha `Cores`): bordas, divisores e estados sutis.
  - Papéis específicos de `$color-neutral-light` (`#727084`) e `$color-neutral-lightest` (`#F8F8FF`) em hierarquia de textos: `[DEFINIR]`
- **Brand Primary** (`$color-brand-primary-*`): cor principal da marca Lumo para ações primárias, CTAs, destaques e elementos interativos.
  - Papel individual de cada tom (`darkest`, `dark`, `principal`, `light`, `lightest`): `[DEFINIR]`
- **Brand Secondary** (`$color-brand-secondary-*`): cor secundária de apoio para acentos, badges, estados complementares e variações de marca.
  - Papel individual de cada tom: `[DEFINIR]`
- **Feedback** (`$color-feedback-positive-*`, `negative-*`, `warning-*`): cores semânticas de sistema exclusivamente para confirmação (`positive`), erro (`negative`) e alerta (`warning`).
  - Regras detalhadas de aplicação por tom: `[DEFINIR]`
- **Regras de sobrescrita white label por rede de cinema:** `[DEFINIR]`

### Onde é proibido usar
- **Proibido** usar cores de feedback (`positive`, `negative`, `warning`) como cor decorativa, fundo de tela ou CTA principal de compra.
- **Proibido** usar `$color-brand-primary-principal` (`#5E50FF`) ou `$color-brand-secondary-principal` (`#974FFF`) como fundo de tela inteira — reservar para ações e destaques.
- **Proibido** usar `$color-neutral-lightest` (`#F8F8FF`) como fundo principal das telas do app — manter experiência **dark-first** de cinema, usando claro apenas em exceções pontuais como QR Code/ingresso ou badges específicos.
- **Contraste mínimo (WCAG):** todo texto normal deve atingir no mínimo **4,5:1** (e **3:1** para texto grande).

### Referência de contraste WCAG (AA/AAA para texto normal ≥ 4,5:1)
- **Sobre fundo escuro (`$color-neutral-darkest` `#17171E`):** `$color-brand-primary-light`, `$color-brand-primary-lightest`, `$color-brand-secondary-light`, `$color-brand-secondary-lightest`, `$color-neutral-lightest`, `$color-feedback-positive-principal`, `$color-feedback-negative-principal` e `$color-feedback-warning-principal`.
- **Sobre fundo claro (`$color-neutral-lightest` `#F8F8FF`):** `$color-brand-primary-darkest`, `$color-brand-primary-dark`, `$color-brand-primary-principal`, `$color-brand-secondary-darkest`, `$color-brand-secondary-dark`, `$color-neutral-darkest`, `$color-neutral-dark`, `$color-neutral-medium`, `$color-neutral-light`, `$color-feedback-positive-dark`, `$color-feedback-negative-dark` e `$color-feedback-warning-darkest`.

---

## Typography

18 tokens individuais cadastrados na collection `Tokens` (`Mode 1`) no Figma, além dos 8 estilos compostos definidos no bloco YAML `typography`.

### Regras de uso (título, texto e botão)

| Papel | Estilo YAML | Tamanho | Peso | Entrelinha | Uso |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Display** | `display` | `$font-size-xl` (ref. `48px`) | `$font-weight-bold` (`700`) | `115%` | Destaque / banner de filme |
| **Título de tela (H1)** | `h1` | `$font-size-lg` (ref. `32px`) | `$font-weight-bold` (`700`) | `120%` | Título principal de tela |
| **Subtítulo / Seção (H2)** | `h2` | `$font-size-md` (ref. `24px`) | `$font-weight-semibold` (`600`) | `125%` | Subtítulos e títulos de seção |
| **Título de card (H3)** | `h3` | `$font-size-sm` (ref. `16px`) | `$font-weight-bold` (`700`) | `130%` | Títulos dentro de cards |
| **Texto padrão (Body)** | `body` | `$font-size-sm` (ref. `16px`) | `$font-weight-regular` (`400`) | `150%` | Corpo de texto e descrições |
| **Texto secundário (Body Small)** | `body-small` | `$font-size-xs` (ref. `14px`) | `$font-weight-regular` (`400`) | `145%` | Informações complementares e apoio |
| **Legenda (Caption)** | `caption` | `$font-size-xxs` (ref. `12px`) | `$font-weight-medium` (`500`) | `140%` | Metadados, horários, classificação e tags |
| **Botão padrão** | `button` | `$font-size-sm` (ref. `16px`) | `$font-weight-bold` (`700`) | `100%` (AUTO) | Rótulo de botões de ação |

- **Uso de `$font-size-xxl` (ref. `64px`):** `[DEFINIR]`
- **Letter spacing:** `[DEFINIR]`

### Família tipográfica

| Nome | Variable (Figma) | Valor | Observação |
| :--- | :--- | :--- | :--- |
| `$font-family` | `font/family` | `"manrope"` (`Manrope`) | Família principal do produto (STRING lowercase na variable) |

### Pesos de fonte

| Nome | Variable (Figma) | Peso | Valor na variable (STRING) | Observação |
| :--- | :--- | :--- | :--- | :--- |
| `$font-weight-light` | `font/weight/light` | `300` | `"light"` | Nativo na Manrope |
| `$font-weight-regular` | `font/weight/regular` | `400` | `"regular"` | Nativo na Manrope |
| `$font-weight-medium` | `font/weight/medium` | `500` | `"medium"` | Nativo na Manrope |
| `$font-weight-semibold` | `font/weight/semibold` | `600` | `"semibold"` | Nativo na Manrope |
| `$font-weight-bold` | `font/weight/bold` | `700` | `"bold"` | Nativo na Manrope |
| `$font-weight-light-italic` | `font/weight/light italic` | `300` | `"light italic"` | Sem itálico nativo na Manrope · `[DEFINIR]` |
| `$font-weight-regular-italic` | `font/weight/regular italic` | `400` | `"regular italic"` | Sem itálico nativo na Manrope · `[DEFINIR]` |
| `$font-weight-medium-italic` | `font/weight/medium italic` | `500` | `"medium italic"` | Sem itálico nativo na Manrope · `[DEFINIR]` |
| `$font-weight-semibold-italic` | `font/weight/semibold italic` | `600` | `"semibold italic"` | Sem itálico nativo na Manrope · `[DEFINIR]` |
| `$font-weight-bold-italic` | `font/weight/bold italic` | `700` | `"bold italic"` | Sem itálico nativo na Manrope · `[DEFINIR]` |

### Tamanhos de fonte

> Nota técnica do Figma: os 7 tokens de `font/size/*` estão cadastrados na collection `Tokens` como `STRING` (`"xxs"` a `"xxl"`), com a escala em pixels (`12px` a `64px`) documentada como referência visual. Conversão para `FLOAT`: `[DEFINIR]`.

| Nome | Variable (Figma) | Referência (px) | Valor na variable (STRING) |
| :--- | :--- | :--- | :--- |
| `$font-size-xxs` | `font/size/xxs` | `12px` | `"xxs"` |
| `$font-size-xs` | `font/size/xs` | `14px` | `"xs"` |
| `$font-size-sm` | `font/size/sm` | `16px` | `"sm"` |
| `$font-size-md` | `font/size/md` | `24px` | `"md"` |
| `$font-size-lg` | `font/size/lg` | `32px` | `"lg"` |
| `$font-size-xl` | `font/size/xl` | `48px` | `"xl"` |
| `$font-size-xxl` | `font/size/xxl` | `64px` | `"xxl"` |

---

## Layout

Escala mobile-first de **7 tokens de espaçamento** (`FLOAT`, scope `GAP`) em múltiplos puros de `8px`:

- `$spacing-xxs` (`spacing/xxs` · `8px` · `1×`): espaçamento mínimo entre elementos próximos (ex.: ícone e texto, label e campo, badges).
- `$spacing-xs` (`spacing/xs` · `16px` · `2×`): padding interno padrão de cards e campos, padding vertical de botões e gaps entre itens de lista.
- `$spacing-sm` (`spacing/sm` · `24px` · `3×`): margem lateral em telas mobile, padding horizontal de botões e separação entre blocos.
- `$spacing-md` (`spacing/md` · `32px` · `4×`): espaçamento entre grupos relacionados de conteúdo.
- `$spacing-lg` (`spacing/lg` · `40px` · `5×`): respiro vertical entre seções médias da interface.
- `$spacing-xl` (`spacing/xl` · `48px` · `6×`): espaçamento entre seções principais de uma tela.
- `$spacing-xxl` (`spacing/xxl` · `64px` · `8×`): maior respiro estrutural entre áreas macro e cabeçalhos.
- **Grid de colunas, breakpoints e largura máxima web:** `[DEFINIR]`

---

## Shapes

Escala de **2 tokens numéricos (`FLOAT`)** de border-radius na collection `Tokens`:

- `$radius-sm` (`radius/sm` · `30px`): cards de filmes, contêineres de sessão, modais e painéis estruturais.
- `$radius-md` (`radius/md` · `90px`): botões pill, campos (inputs) cápsula, tags de sala/formato (IMAX, 3D) e badges.
- **Raio específico para pôsteres de filme:** `[DEFINIR]`

---

## Components

### Botão
- **Finalidade:** disparar ações (não usar para navegação em texto — usar Link). Referência: Carbon Design System adaptado ao padrão dark-first LUMO.
- **Variantes (4):** `Primary`, `Secondary` (contornado/outline), `Ghost` e `Danger`.
- **Estados (6):** `Enabled`, `Hover`, `Active`, `Focus`, `Disabled` e `Loading` (`24` variantes no Figma).
- **Cores semânticas (collection `components` → aliases para `Tokens`):**
  - `Primary`: fundo `color/background/button/primary/*` (`principal` → `dark` → `darkest`, `disabled` em `neutral/medium`); texto/ícone `neutral/lightest` (`primary/lightest` em `loading`, `neutral/light` em `disabled`); borda `focus` em `neutral/lightest` (2px).
  - `Secondary`: fundo transparente (`primary/darkest` em `hover`/`loading`, `primary/dark` em `active`); borda `primary/light` 1px (`neutral/lightest` 2px em `focus`, `primary/dark` em `loading`, `neutral/medium` em `disabled`); texto/ícone `primary/lightest` (`neutral/lightest` em `hover`/`active`, `neutral/light` em `disabled`).
  - `Ghost`: fundo transparente (`neutral/dark` em `hover`/`loading`, `neutral/medium` em `active`); texto/ícone `primary/lightest` (`neutral/lightest` em `hover`/`active`, `neutral/light` em `disabled`); borda `focus` em `neutral/lightest` (2px).
  - `Danger`: fundo `feedback/negative/principal` (`enabled`/`focus`), `feedback/negative/dark` (`hover`/`active`/`loading`), `neutral/medium` (`disabled`); texto/ícone `neutral/darkest` sobre `negative/principal` (5,95:1 AA), `neutral/lightest` sobre `negative/dark` (10,68:1 AAA), `neutral/light` em `disabled`; borda `negative/principal` 1px em `hover` e `neutral/lightest` 2px em `focus`.
- **Raio:** `$radius-md` (`90px`, estilo pill/cápsula).
- **Padding interno:** vertical `$spacing-xs` (`16px`) × horizontal `$spacing-sm` (`24px`).
- **Gap ícone–texto:** `$spacing-xxs` (`8px`).
- **Ícones opcionais:** `Show Leading Icon` e `Show Trailing Icon` (`16×16px` vinculados a `$spacing-xs`), mais `Spinner` (`16×16px`) no estado `Loading`.
- **Tipografia:** estilo `button` (`$font-size-sm` ref. `16px` · `$font-weight-bold` · entrelinha `AUTO`, altura total uniforme de `54px`, acima da área mínima de toque de `48px`).
- **Espessura de borda (`1px` / `2px`):** geometria fixa estrutural (sem token primitivo de `border-width` criado em `Tokens`).

### Campo (Input)
- **Cores:** família **Neutral** para textos, bordas e superfícies; tons específicos e estados (`default`, `focus`, `error`, `disabled`) `[DEFINIR]`.
- **Raio:** `$radius-md` (`90px`, estilo cápsula).
- **Padding interno:** vertical `$spacing-xs` (`16px`) × horizontal `$spacing-xs` (`16px`).
- **Gap label–campo:** `$spacing-xxs` (`8px`).
- **Tipografia (label, valor, placeholder, erro):** `[DEFINIR]`.

### Card
- **Cores:** superfície `$color-neutral-dark` (`#20202A`), com borda/divisor em `$color-neutral-medium` (`#38364D`); cores de texto internas e estados interativos (`pressed`, `selected`) `[DEFINIR]`.
- **Raio:** `$radius-sm` (`30px`, cards de filmes e contêineres de sessão).
- **Padding interno:** `$spacing-xs` (`16px`) em todos os lados.
- **Gap interno entre elementos:** `$spacing-xxs` (`8px`) ou `$spacing-xs` (`16px`).
- **Tipografia de título:** estilo `h3` (`$font-size-sm` ref. `16px` · `$font-weight-bold` · entrelinha `130%`).

---

## Do's and Don'ts

### Do's (Faça)
- Use sempre tokens definidos neste `DESIGN.md` para qualquer cor, espaçamento ou raio — nunca valores soltos.
- Priorize a atmosfera **dark-first** (`$color-neutral-darkest` no fundo, `$color-neutral-dark` em cards e `$color-neutral-medium` em bordas/divisores) para manter o clima imersivo de cinema.
- Use **Brand Primary** para CTAs, ações primárias e elementos interativos; **Brand Secondary** para acentos, badges e estados complementares; e **Feedback** exclusivamente para confirmação, erro e alerta.
- Garanta contraste mínimo WCAG de **4,5:1** para texto normal e **3:1** para texto grande em todas as combinações de superfície e texto.
- Mantenha a experiência **imersiva, ágil e inovadora** em mobile e web, seguindo a escala de `8px` (`$spacing-xxs` a `$spacing-xxl`), `$radius-sm` (`30px`) em cards/modais/painéis e `$radius-md` (`90px`) em botões, campos cápsula, tags e badges.

### Don'ts (Não faça)
- **Não** use cores de feedback (`positive`, `negative`, `warning`) como cor decorativa, fundo de tela ou CTA principal de compra.
- **Não** use `$color-brand-primary-principal` (`#5E50FF`) ou `$color-brand-secondary-principal` (`#974FFF`) como fundo de tela inteira.
- **Não** use `$color-neutral-lightest` (`#F8F8FF`) como fundo principal de telas do app (reservar para exceções pontuais como QR Code/ingresso ou badges específicos).
- **Não** assuma itálico nativo na fonte `Manrope` (os tokens `$font-weight-*-italic` existem como `STRING`, mas a família não possui estilos itálicos nativos).
- **Não** construa interfaces com aparência datada/antiga, poluída/promocional, burocrática/corporativa ou fria/impessoal.
- **Não** crie tokens novos nem renomeie tokens existentes sem alinhamento e justificativa prévia.
