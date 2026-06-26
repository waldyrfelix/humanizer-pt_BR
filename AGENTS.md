# AGENTS.md

Orientação para agentes de IA (Claude Code, Codex, Warp, etc.) que trabalham neste repositório.

## O que é este repositório

Uma **skill de Claude Code / OpenCode** em português do Brasil, escrita em Markdown e YAML. Não há build nem código para rodar. Em tempo de execução, o agente lê o `SKILL.md` (prompt do editor) e o `padroes.yml` (catálogo de padrões).

## Arquivos principais

- `padroes.yml` — **a fonte da verdade dos padrões.** Lista YAML em que cada item tem `id`, `categoria`, `nome`, `gatilhos`, `problema`, `antes` e `depois`. É aqui que padrões novos entram.
- `SKILL.md` — o prompt do editor. Frontmatter YAML (`name`, `version`, `description`, `allowed-tools`) seguido das instruções, da calibração de voz, da personalidade, da orientação de detecção e do exemplo completo. Ele manda o agente **ler o `padroes.yml`**.
- `README.md` — para humanos: instalação, uso, tabela-resumo dos padrões e histórico de versões.

## O contrato de manutenção

`padroes.yml`, `SKILL.md` e `README.md` precisam ficar em sincronia. Ao mudar comportamento ou conteúdo:

- **Padrões:** o catálogo tem hoje **35 padrões numerados** (`id` sequencial de 1 a N). Ao adicionar, remover ou renumerar qualquer um, atualize, na mesma mudança: a tabela de padrões do README, o título "N padrões detectados" e toda referência cruzada. Mantenha a numeração estável, a menos que esteja renumerando de propósito.
- **Versão:** o frontmatter do `SKILL.md` tem o campo `version:` e o `README.md` tem a seção "Histórico de versões". Suba os dois juntos.
- **Correções não óbvias:** se mudar o prompt para tratar uma falha sutil (uma edição repetida errada, uma mudança de tom inesperada), registre uma nota curta no histórico do README explicando o que foi corrigido e por quê.

## Editando os arquivos

- Preserve o YAML válido (formatação e indentação) tanto no `padroes.yml` quanto no frontmatter do `SKILL.md`.
- Nos exemplos do catálogo, o campo `depois` não deve ter travessão (— ou –) e deve usar aspas retas (").
- O texto abaixo do frontmatter do `SKILL.md` é o produto. Edite como um documento de instruções cuidadoso, não como código.
- Valide o `padroes.yml` depois de editar, por exemplo com `ruby -ryaml -e 'YAML.load_file("padroes.yml")'`.
