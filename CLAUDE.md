# CLAUDE.md

Orientações para o Claude Code e outros assistentes de IA que trabalharem neste
repositório.

> Idioma: este documento e as interações neste repositório são em **português do
> Brasil**. Mensagens de commit, descrições de pull request e respostas ao usuário
> devem seguir o mesmo idioma. Identificadores de código (nomes de variáveis,
> funções, arquivos) seguem a convenção do ecossistema escolhido — normalmente
> inglês — a menos que o dono do projeto decida o contrário.

## Estado atual: o repositório está vazio

Isto não é uma omissão deste documento — é o estado real do repositório no commit
que adicionou este arquivo. Fatos verificados:

- Todo o histórico é um **único commit raiz**, `d045d90 "Erase debate project"`
  (03/06/2026), cuja árvore contém **zero arquivos**.
- Os dois branches existentes (`copilot/vscode-mojp8yuh-dci1` e
  `claude/claude-md-docs-2yl9l3`) apontam para esse mesmo commit.
- Não há README, licença, manifesto de pacote, diretório de código, configuração de
  CI nem `.gitignore`.
- O GitHub informa tamanho 0 KB, sem descrição, sem tópicos, sem issues abertas e
  sem pull requests anteriores.

Um projeto anterior ("debate project") existiu aqui e foi apagado por inteiro, em
vez de evoluído no lugar. Nada dele sobreviveu no histórico do git, portanto ele
não pode ser recuperado deste repositório e não deve ser presumido como contexto.

**Logo: não deduza arquitetura, framework, linguagem ou convenção a partir deste
arquivo.** Ainda não há nada aqui com que ser consistente. O que estiver descrito
abaixo como estrutura descreve o que se deve estabelecer, não o que existe.

## Fatos do repositório

| | |
|---|---|
| Remoto | `github.com/psiquiatriaornelas-beep/psiqu` (público) |
| Branch padrão | `copilot/vscode-mojp8yuh-dci1` |
| Visibilidade | Público — presuma que tudo que for commitado é legível por qualquer pessoa |

### O branch padrão é atípico

O branch padrão é `copilot/vscode-mojp8yuh-dci1`, um nome de branch gerado
automaticamente por ferramenta, e não `main` ou `master`. Isso é quase certamente
um acidente de como o repositório foi criado, e não uma escolha deliberada.

Consequências a considerar:

- Pull requests são abertos contra `copilot/vscode-mojp8yuh-dci1` por padrão. Não
  "corrija" a base para `main` — esse branch não existe.
- Scripts, configurações de CI e documentação escritos aqui devem referenciar o
  branch padrão pelo nome apenas após verificá-lo, por exemplo com
  `git symbolic-ref refs/remotes/origin/HEAD --short`, em vez de fixar `main`.
- Renomear o branch padrão para `main` é uma limpeza razoável, mas a decisão é do
  dono do repositório. Pergunte antes de fazer: isso altera a base dos PRs e
  qualquer link externo.

## Convenções de trabalho

### Branches e commits

- Desenvolva em um branch de feature, nunca diretamente no branch padrão.
- Sessões conduzidas pelo Claude Code na web recebem um nome de branch explícito
  (por exemplo, `claude/claude-md-docs-2yl9l3`). Use o branch designado; não faça
  push para outro sem que isso tenha sido pedido.
- Faça push com `git push -u origin <nome-do-branch>`.
- Abra um pull request para o trabalho enviado. Rascunho (draft) é o padrão
  adequado até a mudança estar pronta para revisão.
- Escreva mensagens de commit no modo imperativo, com um assunto que diga o que
  mudou e por quê. Observe que a mensagem do único commit existente começa com um
  BOM UTF-8 perdido (`﻿`); não imite isso — é um artefato de editor.

### Antes de escrever código

Como o repositório está vazio, a primeira mudança substantiva deve também
estabelecer as regras do jogo, mais ou menos nesta ordem:

1. **Confirme a intenção** com o usuário — linguagem, runtime e se isto é uma
   aplicação, um serviço ou um site. Não escolha por ele; "psiqu" e o nome da conta
   sugerem um contexto de consultório de psiquiatria, mas isso é uma inferência,
   não uma especificação.
2. **Adicione um README** dizendo o que é o projeto, antes ou junto do primeiro
   código.
3. **Adicione um manifesto e um lockfile** do ecossistema escolhido
   (`package.json`, `pyproject.toml`, etc.) e versione o lockfile.
4. **Adicione um `.gitignore`** adequado a esse ecossistema, antes do primeiro
   build ou instalação de dependências, para que artefatos nunca entrem no
   histórico.
5. **Adicione formatação, linting e ferramentas de teste** na mesma mudança que
   introduz o código que eles governam, e integre-os à CI.
6. **Atualize este arquivo** com a estrutura real, os comandos reais e as
   convenções reais, substituindo as orientações provisórias acima.

### Tratamento de dados sensíveis

O repositório é público e o contexto do dono parece ser um consultório médico.
Trate isso como uma restrição rígida em toda mudança:

- Nunca faça commit de dados de pacientes, registros de consultas, notas clínicas
  ou qualquer coisa que possa identificar uma pessoa — real ou de aparência
  realista. Use fixtures obviamente sintéticos.
- Nunca faça commit de credenciais, chaves de API, strings de conexão ou arquivos
  `.env`. Adicione `.env` ao `.gitignore` na mesma mudança que introduzir
  configuração por ambiente, e versione um `.env.example` com valores vazios ou de
  exemplo.
- Se em algum momento o projeto passar a lidar com dados de saúde, levante a
  questão de conformidade (LGPD, sigilo médico, resoluções do CFM) com o usuário,
  em vez de projetar armazenamento ou logging para esses dados por conta própria.

## Orientações para assistentes de IA

- **Verifique antes de descrever.** Este arquivo registra o estado em um momento
  específico. Confira a árvore de trabalho antes de confiar em qualquer afirmação
  aqui — especialmente a seção "repositório vazio", que deixa de valer no instante
  em que o primeiro código real chegar.
- **Não invente estrutura.** Se perguntarem sobre "o código do projeto" e o
  repositório ainda estiver vazio, diga isso claramente, em vez de descrever um
  layout plausível.
- **Mantenha este arquivo honesto.** Quando o projeto ganhar estrutura real,
  substitua as seções provisórias pelos comandos reais de build, teste e execução
  — verificados executando-os, não presumidos a partir do manifesto.
