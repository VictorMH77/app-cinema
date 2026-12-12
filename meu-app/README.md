# LUMO — App White Label para Cinemas

Aplicativo **white label** (mobile e web, experiência **dark-first**) para redes de cinemas, voltado ao público assíduo que frequenta o cinema mais de uma vez por mês.

- **Stack:** Flutter
- **Repositório:** https://github.com/VictorMH77/app-cinema.git
- **Design System (Figma):** `LUMO-DS` (espelhado em [DESIGN.md](./DESIGN.md))

---

## Estrutura do Projeto

```text
.
├── AGENTS.md                        # Regras carregadas automaticamente pelo Antigravity
├── DESIGN.md                        # Fonte única de verdade de marca, tokens e componentes
├── DECISOES.md                      # Histórico do que foi decidido e por quê
├── TODO.md                          # Pendências em aberto (fundação, design e features)
├── ASSETS/                          # Logo, ícones e imagens oficiais
├── .agents/
│   └── skills/
│       ├── criar-tela-lumo/         # Skill padronizada para criar telas/widgets no padrão LUMO
│       └── revisar-pr-lumo/         # Skill padronizada para revisar PRs contra DESIGN.md e AGENTS.md
└── .github/
    └── pull_request_template.md     # Checklist obrigatório de Pull Request
```

### Estrutura prevista para o código Flutter (Fundação + Features)

```text
lib/
├── core/
│   ├── theme/        # Tokens gerados do DESIGN.md + suporte a tema white label
│   ├── ui/           # Componentes base reutilizáveis (Button, Input, Card, etc.)
│   ├── models/       # Contratos/entidades compartilhadas (Filme, Sessao, Assento, Ingresso, Combo)
│   └── mocks/        # Dados mockados para desenvolvimento em paralelo sem bloqueio
└── features/
    ├── programacao/  # Catálogo, horários, salas e formatos (IMAX, 3D, etc.)
    ├── assentos/     # Mapa interativo de assentos e seleção
    ├── bomboniere/   # Compra antecipada de combos e snacks
    ├── ingressos/    # Ingresso digital (QR Code) e histórico de sessões
    └── fidelidade/   # Clube de fidelidade, pontos e benefícios
```

---

## Como Trabalhar em Equipe com o Antigravity

O Antigravity lê automaticamente o `AGENTS.md` na raiz do repositório e descobre as skills em `.agents/skills/`. Isso garante que todos os integrantes sigam os mesmos tokens, regras e critérios de qualidade.

### 1. Antes de começar qualquer tarefa
```bash
git checkout main
git pull origin main
git checkout -b feat/nome-da-sua-feature
```

### 2. Regras para manter consistência trabalhando em paralelo
1. **Fundação primeiro:** tokens (`lib/core/theme/`), componentes base (`lib/core/ui/`) e contratos (`lib/core/models/`) vivem na `main`. Nunca duplique um componente base dentro da sua feature.
2. **Escopo isolado:** ao pedir algo ao seu Antigravity, informe explicitamente a pasta da sua feature (ex.: *"trabalhe apenas em `lib/features/bomboniere/`"*).
3. **Zero valores soltos:** toda cor, espaçamento, tipografia e raio deve vir dos tokens do [DESIGN.md](./DESIGN.md) / `lib/core/theme/`.
4. **Mudanças na fundação vão em PR separado:** se precisar alterar `DESIGN.md`, tokens ou `lib/core/ui/`, alinhe com o grupo e abra um PR próprio antes de usar na sua tela.
5. **Sincronia com o Figma:** mudanças visuais de Design System devem atualizar o `Changelog` do arquivo `LUMO-DS` no Figma e o `DESIGN.md` com a mesma versão.

### 3. Antes de abrir o Pull Request
1. Rode as verificações locais:
   ```bash
   flutter analyze
   flutter test
   ```
2. Peça ao seu Antigravity para revisar suas mudanças usando a skill `revisar-pr-lumo`.
3. Abra o PR para `main` preenchendo o checklist do template e peça revisão de pelo menos 1 integrante do grupo.
4. Após o merge, avise o grupo para todos rodarem `git pull origin main`.
