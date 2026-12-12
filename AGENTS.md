# AGENTS.md

## Projeto
Lumo: aplicativo white label para cinemas em Flutter.
Para quem: Público assíduo que frequenta o cinema mais de uma vez por mês. Plataforma: app mobile e web (dark-first).
Repositório: https://github.com/VictorMH77/app-cinema.git

## Antes de começar
- Leia o DESIGN.md inteiro antes de criar ou alterar qualquer coisa visual.
- Leia o DECISOES.md, se existir, para não reabrir o que já foi resolvido.
- Confira o `git status` e a branch atual antes de alterar código (nunca trabalhe direto na `main` em tarefas de feature).
- Se os arquivos se contradisserem, pare e me pergunte.

## Trabalho em equipe (Git e escopo)
- Trabalhe apenas dentro do escopo da feature ou tarefa solicitada (ex.: `lib/features/<feature>/`); não refatore nem altere arquivos de outras features sem pedir antes.
- Antes de criar qualquer widget visual, cor, espaçamento ou raio, verifique se já existe em `lib/core/ui/` ou `lib/core/theme/`.
- Alterações em `DESIGN.md`, tokens (`lib/core/theme/`) ou componentes base (`lib/core/ui/`) devem ir em PR dedicado à fundação, nunca misturadas em um PR de tela.
- Ao concluir uma tarefa em Flutter, rode `flutter analyze` e `flutter test` antes de considerar pronto.

## Como trabalhar
- Responda em português do Brasil.
- Faça uma peça por vez e espere meu OK para seguir.
- Antes de criar token ou componente, procure se já existe um que resolve.
- Se faltar informação, pergunte. Não invente valor, texto ou regra.
- Quando eu tomar uma decisão, registre no DECISOES.md com data e motivo.
- Quando um item do TODO.md for resolvido, apague a linha.

## Nunca
- Usar cor, espaço ou raio com valor solto. Sempre um token.
- Criar token novo sem me mostrar o motivo.
- Apagar ou renomear o que já existe sem eu pedir.

## Pronto quando
- Todo valor vem de um token do DESIGN.md.
- Todos os estados pedidos existem.
- Texto tem contraste mínimo de 4,5:1 (3:1 se for texto grande).
- Você listou o que fez e o que ficou em dúvida.
