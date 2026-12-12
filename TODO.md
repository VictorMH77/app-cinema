# TODO.md

> Regra do `AGENTS.md`: quando um item for resolvido, apague a linha.

## Setup e Colaboração
- [ ] Aceitar licença do Xcode (`sudo xcodebuild -license`) e subir commit inicial para `https://github.com/VictorMH77/app-cinema.git`
- [ ] Definir a divisão de features e o responsável (guardião) pelo Design System entre os integrantes do grupo

## Fundação Flutter (fazer na `main` antes de paralelizar telas)
- [ ] Inicializar projeto Flutter (mobile + web) com `analysis_options.yaml` rigoroso
- [ ] Criar camada de tokens em `lib/core/theme/` espelhando o `DESIGN.md` v0.2.0 (com suporte a sobrescrita white label)
- [ ] Criar componentes base em `lib/core/ui/` (`LumoButton`, `LumoInput`, `LumoCard`)
- [ ] Definir contratos de dados (`lib/core/models/`) e mocks (`lib/core/mocks/`) para Programação, Assentos, Bomboniere, Ingressos e Fidelidade

## Pendências de Design marcadas como `[DEFINIR]` no `DESIGN.md`
- [ ] Definir papéis individuais dos tons de `Brand Primary`, `Brand Secondary`, `Feedback` e hierarquia de `Neutral Light`/`Lightest`
- [ ] Definir regras de sobrescrita white label por rede de cinema (quais tokens mudam por marca)
- [ ] Definir uso de `$font-size-xxl` (64px), `letter-spacing`, estratégia para itálicos na `Manrope` e conversão de `font/size/*` para `FLOAT` no Figma
- [ ] Definir grid de colunas, breakpoints e largura máxima web
- [ ] Definir raio específico para pôsteres de filme
- [ ] Definir estados completos e tipografia de `Campo (Input)` e estados interativos (`pressed`, `selected`) de `Card`
