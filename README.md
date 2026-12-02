# Como montar equipes de agentes no Claude Code (modelo "Master + líderes + agentes")

Guia prático do jeito que eu organizo meu workspace. Funciona no **Claude Code** (app desktop ou terminal). Não precisa programar: tudo é arquivo `.md` numa pasta.

---

## 1. A ideia em uma frase
Uma pasta raiz com um **Master** (assistente geral que conhece todos os projetos). Cada projeto tem sua pasta com um **líder** (a sessão aberta naquela pasta) e uma **equipe de agentes** especializados. Você fala normal; o líder decide quem faz, delega, confere e devolve o resultado.

```
C:\Workspace\                 ← sessão aberta aqui = MASTER
├── CLAUDE.md                 ← índice de todos os projetos + regras do Master
├── notas\                    ← "segundo cérebro": fonte da verdade dos fatos
├── empresa\                  ← sessão aberta aqui = líder da empresa
│   ├── CLAUDE.md             ← quem é o líder, regras do projeto
│   ├── STATUS.md             ← estado atual (curto)
│   └── .claude\agents\       ← a equipe
│       ├── vendas.md
│       ├── marketing.md
│       ├── ops.md
│       ├── financeiro.md
│       └── dev.md
├── sistema-cliente-x\        ← projeto de software
│   ├── CLAUDE.md
│   ├── STATUS.md
│   └── .claude\agents\
│       ├── backend.md
│       ├── front.md
│       ├── dados-seguranca.md
│       └── qa.md
└── financas\                 ← equipe pessoal (ex.: gestor financeiro)
    └── .claude\agents\...
```

Agentes em `~\.claude\agents\` (pasta do usuário) valem para **todos** os projetos. Os de `<projeto>\.claude\agents\` só valem quando a sessão está naquela pasta.

---

## 2. Os três níveis

| Nível | O que é | Onde mora |
|---|---|---|
| **Master** | Sessão aberta na raiz. Responde "onde está X?", "como está tudo?", "o que faço hoje?", e cria projetos e equipes novas. Não faz trabalho pesado de projeto: abre uma sessão na pasta do projeto para isso. | `CLAUDE.md` da raiz |
| **Líder** | Sessão aberta na pasta do projeto. Recebe o pedido, escolhe o agente, delega (em paralelo quando dá), confere e consolida. | `CLAUDE.md` do projeto |
| **Agente** | Especialista com escopo fechado, modelo próprio e ferramentas limitadas. Entrega por arquivo e termina com `Próximo: <agente> — <ação>`. | `.claude\agents\<nome>.md` |

**Regra técnica importante:** subagente **não chama** outro subagente. Quem encadeia é sempre o líder (a sessão principal). Por isso cada agente termina dizendo quem é o próximo, e o líder executa.

---

## 3. Formato de um agente (copie e adapte)

```markdown
---
name: qa
description: QA do projeto. Use para escrever e rodar testes, medir desempenho e relatar falhas. Não escreve regra de negócio nova.
model: haiku
tools: Read, Write, Edit, Glob, Grep, Bash
---

# QA e validação

## Antes de agir
Leia `CLAUDE.md`, `STATUS.md` e a tarefa que o líder passou.

## Escopo
- O que ele faz (lista curta e concreta).

## Regras
- Dados fictícios sempre.
- Não altere regra de negócio para o teste passar: relate ao líder.
- Não marque tarefa como concluída: quem marca é o líder.
- Se falhar 2 vezes, pare e relate o erro com a saída.
- Sem `git push`, sem publicar, sem enviar mensagem.

## Entrega
Devolva: o que fez, resultado, falhas e o que ficou de fora. Termine com `Próximo: <agente ou tarefa>`.
```

Dicas do cabeçalho:
- **`description`** é o que faz o líder escolher o agente sozinho. Escreva "Use para ..." com exemplos de pedidos.
- **`model`**: `opus` para direção, estratégia e segurança; `sonnet` para código e texto do dia a dia; `haiku` para tarefas mecânicas (testes, checklists, auditoria só de leitura). Economiza muito.
- **`tools`**: dê só o necessário. Um auditor só precisa de `Read, Grep, Glob`. Só o diretor/líder recebe `Agent`.

---

## 4. Formato do CLAUDE.md do líder (esqueleto)

```markdown
# <Projeto>: líder e equipe

A sessão aberta nesta pasta é o **líder**. O usuário fala normal; você decide quem faz,
aciona os agentes (em paralelo quando independentes), confere e consolida.

## Missão
<1 parágrafo: o que o projeto precisa entregar>

## Fontes (leia antes de responder; nunca de memória)
| O quê | Onde |
|---|---|
| Estado atual | `STATUS.md` |
| Preços | `notas\precos.md` (fonte única; nunca copie valores) |

## A equipe
| Agente | Quando usar |
|---|---|
| vendas | proposta, orçamento, abordagem, follow-up |
| ops | pipeline, status, métricas |

## Fluxos em cadeia
- Lead novo → proposta: ops (qualifica) → vendas (proposta) → financeiro (margem) → ops (registra).
- Venda fechada: ops (cliente + status) → financeiro (caixa) → marketing (vira case).

## Regras que não mudam
- Nada sai para fora (mensagem, post, deploy, `git push`) sem o OK do usuário.
- Desconto, prazo e preço fora da tabela: sempre com o usuário.
- Ao terminar: atualizar `STATUS.md`.
```

**Passar o bastão por arquivo:** cada agente grava a entrega numa pasta fixa (propostas em `CLIENTES\<nome>\`, leads em `LEADS\`, conteúdo em `conteudo\`). Assim o próximo agente lê de lá e nada se perde entre conversas.

---

## 5. Como o Master cria uma equipe nova (o prompt)

Abra a sessão na raiz e mande algo assim:

```
Quero uma equipe de agentes para <projeto/área>.
Objetivo: <o que precisa sair no fim>.
Quem decide as coisas: eu. Nada sai pra fora sem meu OK.

Faça:
1. Crie a pasta <nome>\ com CLAUDE.md (líder), STATUS.md e .claude\agents\.
2. Proponha de 3 a 6 agentes, cada um com escopo fechado, sem sobreposição.
   Para cada um: nome, description com "Use para...", model (opus/sonnet/haiku) e tools mínimas.
3. Escreva os fluxos em cadeia (quem entrega a quem e em que pasta).
4. Registre o projeto na tabela do CLAUDE.md da raiz.
5. Me mostre a equipe numa tabela antes de eu começar a usar.
```

Depois disso, **abra uma sessão nova dentro da pasta do projeto**: essa sessão já nasce como líder, porque lê o `CLAUDE.md` dali.

Exemplos de equipes que eu uso:
| Equipe | Líder | Agentes |
|---|---|---|
| Agência | diretor | vendas, marketing, ops, financeiro, dev |
| Sistema para cliente (.NET + front) | tech lead | backend, front, dados-seguranca, qa |
| Produto SaaS pequeno | produto | produto-piloto, backend, front-qa, integração WhatsApp |
| Finanças pessoais | gestor financeiro | tesoureiro, conciliador PF/PJ, dívidas, patrimônio, mercado, renda fixa, investimentos |
| Global (todos os projetos) | — | auditor de infraestrutura (haiku, só leitura), especialista de LinkedIn, negociador de contrato |

---

## 6. Comandos (atalhos de uma palavra)
Arquivos `.md` em `~\.claude\commands\` (globais) ou `<projeto>\.claude\commands\`. O nome do arquivo vira `/comando`.

```markdown
---
description: Visão geral de tudo em uma leitura
---
Leia `notas\PAINEL.md` e o `STATUS.md` de cada projeto listado no CLAUDE.md da raiz.
Responda em até 10 linhas: o que andou, o que está travado, o que vence em 3 dias.
```

Os meus: `/status-geral`, `/task` (põe tarefa na rotina com data certa), `/domingo` (planejamento da semana), `/proposta`, `/leads`, `/sprint`.

---

## 7. Regras que salvaram meu tempo
1. **Uma fonte da verdade por assunto** (preço num arquivo só; estado no `STATUS.md`). Agente lê na hora, nunca copia.
2. **STATUS.md curto** (até ~350 palavras): estado atual, próximos passos, bloqueios. Histórico vai para outro arquivo.
3. **"Dependências cruzadas"** no STATUS: se algo de um projeto afeta outro, anota lá, para a outra sessão saber.
4. **Autonomia com trava:** o que é reversível, o agente faz sozinho. Perguntar só antes de `git push`, apagar ou enviar/publicar algo.
5. **Dado sensível fora dos arquivos indexados** (saúde, finanças, credenciais). Senha nunca em nota.
6. **Uma sessão por projeto.** Trabalho longo de projeto não se faz no Master; abre a sessão na pasta certa.
7. **Agente de auditoria semanal** (haiku, só leitura): acha STATUS velho, projeto sem CLAUDE.md, tarefa esquecida.
8. **Recomendação, não cardápio:** peça no CLAUDE.md "1 recomendação clara com números", senão vem 5 opções.

---

## 8. Começando do zero (30 min)
1. Crie a pasta raiz e um `CLAUDE.md` com a tabela de projetos (mesmo que tenha 1).
2. Crie `~\.claude\CLAUDE.md` com suas preferências gerais (idioma, tom, o que pode fazer sem perguntar).
3. Abra o Claude Code na raiz e cole o prompt da seção 5 para o seu primeiro projeto.
4. Abra uma sessão na pasta do projeto e peça algo real. Ajuste os agentes conforme for usando: a `description` é o que mais precisa de ajuste.
