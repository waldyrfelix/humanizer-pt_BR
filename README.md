# Humanizador (PT-BR)

Uma skill para Claude Code e OpenCode que tira a "cara de IA" de textos em português do Brasil, deixando a escrita mais natural e humana.

É a adaptação brasileira do [humanizer](https://github.com/blader/humanizer): em vez de traduzir a lista de tiques do inglês, ela usa um catálogo próprio (`padroes.yml`) levantado a partir de como a IA realmente escreve em PT-BR.

## Como funciona

A skill tem dois arquivos que trabalham juntos:

- **`padroes.yml`** é a fonte da verdade: o catálogo dos padrões de escrita com cara de IA, cada um com gatilhos, explicação e exemplo antes/depois. Você expande esse arquivo quando descobrir um padrão novo.
- **`SKILL.md`** é o prompt do editor: lê o `padroes.yml`, aplica os padrões e roda um ciclo de rascunho, auditoria e versão final.

## Instalação

> A skill são vários arquivos (`SKILL.md` + `padroes.yml`). Clonar o repositório já traz tudo. Se for copiar manualmente, copie os dois.

### Claude Code

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/waldyrfelix/humanizer-pt_BR.git ~/.claude/skills/humanizador
```

### OpenCode

```bash
mkdir -p ~/.config/opencode/skills
git clone https://github.com/waldyrfelix/humanizer-pt_BR.git ~/.config/opencode/skills/humanizador
```

> **Obs.:** o OpenCode também varre `~/.claude/skills/`, então, se você usa as duas ferramentas, um único clone em `~/.claude/skills/humanizador/` já basta.

## Uso

```
/humanizador

[cole seu texto aqui]
```

Ou peça direto para o modelo:

```
Humaniza esse texto: [seu texto]
```

### Calibração de voz

Para a reescrita sair no seu estilo, mande uma amostra da sua própria escrita:

```
/humanizador

Aqui vai uma amostra da minha escrita para imitar a voz:
[cole 2 ou 3 parágrafos seus]

Agora humaniza este texto:
[cole o texto de IA]
```

A skill analisa o seu ritmo de frase, suas escolhas de palavra e seus tiques, e aplica isso na reescrita, em vez de devolver um texto "limpo" genérico.

## Princípios

- **Reescreve, não apaga.** Cobre tudo o que o original cobria.
- **Não inventa erros.** Nunca adiciona typo, erro de gramática ou gíria forçada só para "parecer humano".
- **Procura aglomerados de tiques**, não um sinal isolado, para não estragar prosa humana legítima.

## 35 padrões detectados

A lista completa, com gatilhos e exemplos, está em [`padroes.yml`](padroes.yml). Resumo:

### Conteúdo

| # | Padrão | Antes | Depois |
|---|--------|-------|--------|
| 1 | Inflar importância e significância | "marcando um momento decisivo na evolução de..." | "abriu em 1990 e virou ponto de encontro do bairro" |
| 2 | Linguagem promocional | "no coração da serra, um destino imperdível" | "fica na serra, conhecida pela festa de inverno" |
| 3 | Seções "Desafios e Perspectivas" | "Apesar dos desafios, continua a prosperar" | fatos concretos sobre o problema real |
| 4 | Clichês e exemplos vagos | "nos dias de hoje, num mundo cada vez mais conectado" | "desde 2020, lojas vendem pelo WhatsApp" |
| 5 | Atribuição vaga de autoridade | "especialistas afirmam, estudos apontam" | "estudo da USP de 2023 com 200 alunos" |
| 6 | Tom de coach e autoajuda | "a chave do sucesso é sair da zona de conforto" | "quem topa tarefas novas aprende mais rápido" |
| 7 | Tom enciclopédico (Wikipedia) | "uma das bebidas mais consumidas, papel central" | "você provavelmente já tomou café hoje" |

### Linguagem

| # | Padrão | Antes | Depois |
|---|--------|-------|--------|
| 8 | Gerúndio de enfeite | "refletindo as cores, reforçando o vínculo" | "usa azul e amarelo. O dono diz que..." |
| 9 | Conectivos mecânicos | "É importante ressaltar que... Além disso..." | direto ao ponto |
| 10 | Advérbios enfatizadores | "realmente incrível, vai certamente mudar" | sem os enfatizadores |
| 11 | Hedging excessivo | "é possível que talvez, de certa forma" | "deve reduzir a fila, mas faltam dados" |
| 12 | Paralelismos negativos | "não é só prático, é transformador" | diz o ponto direto |
| 13 | Regra de três | "inovação, inspiração e transformação" | número natural de itens |
| 14 | Repetição ou sinônimo forçado | "protagonista... herói... figura principal" | "protagonista" (repete quando for mais claro) |
| 15 | Fuga do "é/são" | "configura-se como, conta com" | "é, tem" |
| 16 | Falsas amplitudes | "do átomo às galáxias, do nascimento à dança" | "fala de átomos, estrelas e galáxias" |
| 17 | Voz passiva / sem sujeito | "não é necessário cadastro, resultados são salvos" | "você não precisa se cadastrar; o sistema salva" |
| 18 | Fórmulas de aforismo | "a confiança é a moeda dos negócios" | a afirmação concreta |
| 19 | Autoridade retórica | "no fundo, o que realmente importa" | diz o ponto direto |

### Estilo

| # | Padrão | Antes | Depois |
|---|--------|-------|--------|
| 20 | Travessões e pontuação previsível | "o plano — sem aviso — afeta milhares" | vírgula, parênteses ou ponto e vírgula |
| 21 | Negrito e marcação em excesso | "**produtividade**, **estresse**, **foco**" | sem o negrito mecânico |
| 22 | Listas demais / item com cabeçalho | "**Rapidez:** ... **Segurança:** ..." | texto corrido |
| 23 | Emojis decorativos | "🚀 Lançamento: 💡 Dica:" | sem emoji |
| 24 | Aspas curvas | aspas “curvas” | aspas "retas" |
| 25 | Caixa Alta Inicial em títulos | "## Negociações Estratégicas E Parcerias" | "## Negociações estratégicas e parcerias" |
| 26 | Frases de impacto em sequência | "Sem dó. Sem pausa. Sem volta." | frases com tamanho variado |

### Ritmo e estrutura

| # | Padrão | Antes | Depois |
|---|--------|-------|--------|
| 27 | Ritmo uniforme | frases todas do mesmo tamanho | alterna curto e longo |
| 28 | Aberturas que resumem / sinalização | "Neste artigo, vamos explorar" | começa pelo conteúdo |
| 29 | Estrutura pergunta-resposta | "Quer vender mais? Foque no cliente." | prosa direta |
| 30 | Conclusões redundantes e genéricas | "o futuro é promissor" | plano ou fato específico |
| 31 | Redundância (repetir / dizer o óbvio) | "ou seja... em outras palavras..." | diz uma vez |

### Comunicação

| # | Padrão | Antes | Depois |
|---|--------|-------|--------|
| 32 | Artefatos de chatbot e templates | "Claro! Aqui está... Espero ter ajudado!" | remove |
| 33 | Tom bajulador e servil | "Excelente pergunta! Você está certíssimo!" | responde direto |
| 34 | Linguagem inconsistente com o canal | legenda de Instagram em tom cartorial | "Gente, saiu coisa nova hoje" |

### Enchimento

| # | Padrão | Antes | Depois |
|---|--------|-------|--------|
| 35 | Frases de enchimento | "com o intuito de, devido ao fato de que" | "para, porque" |

## Como adicionar um padrão novo

1. Abra [`padroes.yml`](padroes.yml) e copie um bloco existente para o fim da lista.
2. Use o próximo `id` livre e escolha a `categoria` (`conteudo`, `linguagem`, `estilo`, `ritmo`, `comunicacao`, `enchimento`).
3. Preencha `nome`, `gatilhos`, `problema`, `antes` e `depois` (sem travessão e com aspas retas no `depois`).
4. Atualize a contagem ("35 padrões") e a tabela aqui no README e a `version` no `SKILL.md`.

## Exemplo completo

**Antes (com cara de IA):**
> Excelente pergunta! Aqui está um texto sobre o tema. Espero ter ajudado!
>
> A programação assistida por IA é uma prova viva do potencial transformador dos grandes modelos de linguagem, marcando um momento decisivo na evolução do desenvolvimento de software. No cenário tecnológico cada vez mais dinâmico de hoje, essas ferramentas inovadoras estão redefinindo como os engenheiros criam, iteram e entregam.
>
> - 💡 **Velocidade:** a geração de código é completamente mais rápida.
> - 🚀 **Qualidade:** a qualidade da saída foi totalmente aprimorada.
>
> Em conclusão, o futuro é promissor. Tempos empolgantes nos aguardam nessa jornada rumo à excelência!

**Depois (humanizado):**
> Assistente de código com IA te deixa mais rápido na parte chata. Não em tudo, e em arquitetura definitivamente não.
>
> Eles mandam bem no trivial: config, esqueleto de teste, aquela refatoração repetitiva. E mandam bem também em parecer certos estando errados. Já aceitei sugestão que compilou, passou no lint e ainda assim errou o ponto, porque eu tinha desligado o cérebro.
>
> Se você trata feito autocomplete e revisa cada linha, ajuda. Se usa pra não pensar, vai te ajudar a publicar bug mais rápido.
>
> O único freio de verdade é teste. Sem ele, é chute.

## Referências

- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) — base da skill original em inglês
- [humanizer](https://github.com/blader/humanizer) — projeto original que inspirou esta versão PT-BR

## Histórico de versões

- **3.0.0** — Versão em português do Brasil. Padrões movidos para um catálogo externo (`padroes.yml`) como fonte da verdade, levantado a partir de como a IA escreve em PT-BR (não da tradução do inglês). Skill renomeada para `humanizador`. Travessão reenquadrado como tique de IA (legítimo, mas marcado). Sinais que pediam "erro humano" (gramática perfeita, ausência de typos, erros factuais) foram retirados, e a orientação de regionalismos, perspectiva pessoal e concretude foi para a seção de personalidade. 35 padrões no total.

### Histórico da base em inglês (até 2.8.0)

- **2.8.0** — Padrões de cadência #31-33 (remates fabricados, fórmulas de aforismo, aberturas conversacionais).
- **2.7.0** — Travessão vira corte obrigatório; tiques de preenchimento especulativo e escrita ancorada em diff.
- **2.6.0** — Limpeza: consolidação dos fluxos duplicados e personalidade restrita a conteúdo com voz.
- **2.5.x** — Voz passiva, enquadramento persuasivo, sinalização e cabeçalhos fragmentados.
- **2.4.0** — Calibração de voz a partir de amostras.
- **2.0.0–2.3.0** — Reescrita com base no artigo da Wikipedia e exemplos antes/depois.
- **1.0.0** — Versão inicial.

## Licença

MIT
