# DIO Agent: Mentor de Cibersegurança

> Trabalho final do curso **AWS Cibersegurança** da [DIO](https://dio.me). Evolução do [DIO Agent](https://github.com/digitalinnovationone/dio-agent) para atuar também como **mentor de cibersegurança** (código e servidores), sem treinar nenhum modelo novo: toda a especialização vem dos arquivos de contexto, persona e skills do projeto.

O **DIO Agent** acompanha você na sua jornada de estudos na [DIO](https://dio.me). Nesta versão, além de ajudar em Bootcamps, Formações, Cursos e Desafios, ele analisa problemas de segurança como um profissional da área faria: **pergunta sobre o cenário antes de agir**, mede impacto, probabilidade e severidade sempre no mesmo formato e guia você com perguntas e dicas. Se você pedir diretamente a resposta ou o código corrigido, ele também mostra e explica o porquê de cada mudança.

---

## Três palavras para começar

- **Agente de IA:** um chatbot responde perguntas. Um *agente* vai além: lê, planeja e executa passos para ajudar você a alcançar um objetivo.
- **Harness:** é o programa onde o agente roda (como o Google Antigravity ou o Hermes). O agente é o mentor, e o harness é a sala onde vocês se encontram.
- **Skill:** é uma habilidade do agente, descrita em um guia passo a passo (`SKILL.md`). Você não precisa chamar a skill pelo nome: o agente percebe o que você precisa e usa a certa sozinho.

Esses e outros termos estão no [Glossário](docs/glossary.md).

---

## O que o agente aprendeu (e por quê)

Em vez de soltar um comando pronto ou um trecho de código sem conhecer o ambiente, o agente agora pensa pelo lado da defesa e ensina enquanto analisa:

- **Foco técnico:** segurança de código e APIs (**AppSec**, como SQL Injection, login e OWASP Top 10) e servidores (**Infraestrutura**, como Ubuntu, portas, SSH e firewall).
- **Referências usadas:** tríade CID (Confidencialidade, Integridade e Disponibilidade), tabela `Impacto × Probabilidade = Severidade`, `CWE`, `OWASP Top 10` e `MITRE ATT&CK` olhando para a defesa.
- **Guia primeiro, mostra se você pedir:** começa fazendo perguntas e dando dicas aos poucos. Se você pedir diretamente a resposta ou o código corrigido, ele mostra e explica cada ajuste, mas nunca entrega payloads prontos para atacar sistemas reais.
- **Uso ético:** análises e testes valem só para código e servidores seus, de laboratório ou com permissão clara.

---

## Melhorias que eu incluí

Além do mínimo pedido no desafio (a skill de análise de vulnerabilidades, a base de conhecimento e os ajustes na persona e no `AGENTS.md`), o projeto também traz:

1. **Ficha sempre no mesmo formato (`vulnerability-analysis`):** toda análise sai com os mesmos campos (`CWE`/`OWASP`, `MITRE ATT&CK` na visão defensiva, tríade CID, o que foi encontrado, impacto, probabilidade, severidade, caminho para corrigir e como confirmar que resolveu). Fica bem mais fácil comparar casos e ver o antes e depois da correção.
2. **Testes de segurança em laboratório (`security-testing`):** ajuda a planejar e conferir testes defensivos e seguros antes de dar uma correção como pronta.
3. **Trilha de estudos em cibersegurança (`cybersecurity-study-path`):** monta um plano em fases ligado aos tipos de experiência da DIO.
4. **Revisão DevSecOps (`devsecops-review`):** checklist para revisar mudanças, *diffs* ou *Pull Requests* antes de ir para produção.

---

## Arquivos criados e alterados

### Criados
- [`agent/knowledge/security-basics.md`](agent/knowledge/security-basics.md): conceitos básicos (vulnerabilidade, ameaça, risco e impacto), tríade CID, tabela `Impacto × Probabilidade`, OWASP, CWE, MITRE ATT&CK, boas práticas de código e servidores, e regras de ética em laboratório.
- [`skills/vulnerability-analysis/SKILL.md`](skills/vulnerability-analysis/SKILL.md) e [`README.md`](skills/vulnerability-analysis/README.md): análise defensiva com ficha sempre no mesmo formato.
- [`skills/security-testing/SKILL.md`](skills/security-testing/SKILL.md) e [`README.md`](skills/security-testing/README.md): planejamento e revisão de testes defensivos em laboratório.
- [`skills/cybersecurity-study-path/SKILL.md`](skills/cybersecurity-study-path/SKILL.md) e [`README.md`](skills/cybersecurity-study-path/README.md): trilha de estudos em cibersegurança por fases.
- [`skills/devsecops-review/SKILL.md`](skills/devsecops-review/SKILL.md) e [`README.md`](skills/devsecops-review/README.md): revisão de segurança de mudanças e PRs antes da produção.
- [`labs/app.py`](labs/app.py): exemplo propositalmente vulnerável a SQL Injection, só para estudo em laboratório local.
- [`labs/app_fixed.py`](labs/app_fixed.py): exemplo de **uma das saídas de resposta do agente** (quando pedimos a correção), trocando a f-string por consulta parametrizada no `sqlite3` e fechando a conexão com `try/finally`.

> **Sobre o `labs/app_fixed.py`:** esse arquivo registra uma saída real de resposta do agente para corrigir o SQL Injection da função `fazer_login` no laboratório. Como está anotado no próprio código, em um sistema real a senha também nunca deve ficar em texto puro no banco (use hash seguro, como Argon2 ou bcrypt).

### Alterados
- [`agent/persona.md`](agent/persona.md): nova seção explicando como o agente atua em cibersegurança (entender o cenário, olhar para o risco, conduzir primeiro e cuidar da ética).
- [`AGENTS.md`](AGENTS.md): inclusão de `agent/knowledge/security-basics.md` na base de conhecimento e registro das 4 novas skills na tabela de **Skills**.
- [`README.md`](README.md): explicação da especialização, dos arquivos, das melhorias e de como rodar no Antigravity e no Hermes.

---

## Como rodar o agente no harness

Você pode usar este mesmo projeto em mais de um harness. Todos eles leem o arquivo [`AGENTS.md`](AGENTS.md) sozinhos.

### No Google Antigravity
1. Baixe ou clone este repositório.
2. Abra a pasta do projeto (a que tem o [`AGENTS.md`](AGENTS.md)) no Google Antigravity.
3. O harness já carrega o `AGENTS.md` automaticamente, então é só começar a conversar. A busca na web também já vem funcionando.

### No Hermes (terminal / VS Code)
1. Instale o Hermes pela documentação oficial: https://hermes-agent.nousresearch.com/docs
2. Abra o terminal **dentro da pasta do projeto** (a que tem o `AGENTS.md`, `agent/` e `skills/`).
   > **Cuidado:** se você rodar o `hermes` em outra pasta, ele não vai achar os arquivos de persona, conhecimento e skills do agente.
3. Rode o comando `hermes` no terminal e comece a conversar normalmente.

*(Se usar um harness sem busca na web própria, veja [como conectar o You.com](docs/youcom-mcp.md).)*

---

## As skills do agente

### Skills de cibersegurança (novas)

| Skill | Para que serve | Documentação |
|-------|----------------|--------------|
| [`vulnerability-analysis`](skills/vulnerability-analysis/SKILL.md) | Analisa falhas em código ou servidor com ficha sempre no mesmo formato (`Impacto × Probabilidade = Severidade`) | [README](skills/vulnerability-analysis/README.md) |
| [`security-testing`](skills/security-testing/SKILL.md) | Ajuda a planejar e revisar testes defensivos e éticos em laboratório | [README](skills/security-testing/README.md) |
| [`cybersecurity-study-path`](skills/cybersecurity-study-path/SKILL.md) | Monta uma trilha de estudos em cibersegurança ligada à DIO | [README](skills/cybersecurity-study-path/README.md) |
| [`devsecops-review`](skills/devsecops-review/SKILL.md) | Revisa mudanças, *diffs* ou PRs antes de ir para produção | [README](skills/devsecops-review/README.md) |

### Skills originais do DIO Agent (mantidas)

| Skill | Para que serve | Experimente pedir |
|-------|----------------|-------------------|
| [Plano de estudos](skills/study-plan/SKILL.md) | Organiza o que estudar, em que ordem e em quanto tempo | "Quero concluir este Bootcamp em 2 meses, me ajuda?" |
| [Destravar desafio](skills/unblock-challenge/SKILL.md) | Conduz você até a solução de um desafio, sem dar a resposta pronta | "Travei nesse desafio, me ajuda?" |
| [Explicar conceito](skills/explain-concept/SKILL.md) | Explica conceitos de forma simples, com analogias e exemplos | "Não entendi o que é uma API." |
| [Pesquisa na web](skills/web-search/SKILL.md) | Responde dúvidas atuais (versões, lançamentos, mercado) com fontes citadas | "Qual a versão estável do Node hoje?" |
| [Revisão de portfólio](skills/portfolio-review/SKILL.md) | Dá feedback sobre o seu portfólio e GitHub antes de buscar vagas | "O que falta no meu GitHub para uma vaga júnior?" |
| [Caminho AI Builder](skills/ai-builder-path/SKILL.md) | Ajuda você a escolher o próximo passo na Carreira AI Builder | "Qual Formação AI Builder combina comigo?" |

---

## Exemplos de prompt para testar

**Análise de vulnerabilidade (AppSec, usando `labs/app.py`)**
```text
Atue como especialista em AppSec e analise o arquivo labs/app.py do meu laboratório local.
Quero a ficha de análise de vulnerabilidade (impacto, probabilidade, severidade, tríade CID,
CWE e MITRE ATT&CK) e que você me guie aos poucos na correção.
```
*(Depois, peça diretamente a correção e compare com [`labs/app_fixed.py`](labs/app_fixed.py), que mostra uma das saídas de resposta do agente.)*

**Cenário aberto de servidor (Ubuntu exposto)**
```text
Tenho um servidor Ubuntu de laboratório exposto na internet.
Quais passos de segurança devo seguir?
```
*(O agente deve perguntar sobre o cenário antes de sugerir qualquer comando.)*

**Teste de segurança em laboratório**
```text
Corrigi o labs/app.py no meu laboratório local para usar consulta parametrizada.
Me ajuda a planejar um teste de segurança seguro para confirmar que o SQL Injection foi resolvido?
```

**Revisão DevSecOps (antes da produção)**
```text
Antes de fazer merge deste PR em produção, vou colar o diff da parte de login.
Faz uma revisão DevSecOps comigo e me diz se pode seguir?
```

**Trilha de estudos em cibersegurança**
```text
Quero montar uma trilha de estudos em cibersegurança com foco em AppSec.
Tenho 4 horas por semana e sei o básico de Python. Por onde começo?
```

---

## Prints e evidências

Quando rodar os testes no seu harness (Antigravity ou Hermes), vale colocar aqui os prints das conversas para deixar o portfólio mais forte:
- análise inicial do `labs/app.py` (com a ficha e as perguntas/dicas);
- resposta corrigida dada pelo agente (comparada com `labs/app_fixed.py`) e nova revisão depois da correção;
- perguntas sobre o cenário no caso do servidor Ubuntu de laboratório exposto;
- (opcional) a mesma pergunta feita em um chat genérico, para comparar a diferença.

---

## Estrutura do repositório

```text
dio-agent/
├── README.md                        Este guia
├── AGENTS.md                        Definição do agente e lista das skills (lida pelo harness)
├── CLAUDE.md                        Atalho para o Claude Code
├── agent/
│   ├── persona.md                   Jeito de falar, valores e foco em cibersegurança
│   └── knowledge/
│       ├── dio-platform.md          Contexto sobre a plataforma DIO
│       ├── learning-experiences.md  Tipos de experiência educacional da DIO
│       └── security-basics.md       Conceitos, tríade CID, tabela de risco e boas práticas
├── labs/
│   ├── app.py                       Código de laboratório vulnerável a SQL Injection
│   └── app_fixed.py                 Saída de resposta do agente (consulta parametrizada)
├── skills/
│   ├── README.md                    Como criar skills no DIO Agent
│   ├── vulnerability-analysis/      SKILL.md + README.md (análise de vulnerabilidades)
│   ├── security-testing/            SKILL.md + README.md (testes em laboratório)
│   ├── cybersecurity-study-path/    SKILL.md + README.md (trilha em cibersegurança)
│   ├── devsecops-review/            SKILL.md + README.md (revisão antes da produção)
│   ├── ai-builder-path/             Skill original
│   ├── explain-concept/             Skill original
│   ├── portfolio-review/            Skill original
│   ├── study-plan/                  Skill original
│   ├── unblock-challenge/           Skill original
│   └── web-search/                  Skill original
└── docs/
    ├── glossary.md                  Glossário de termos
    └── youcom-mcp.md                Como conectar a busca do You.com
```

---

## Baseado no projeto oficial

Este projeto parte do repositório base [`digitalinnovationone/dio-agent`](https://github.com/digitalinnovationone/dio-agent). Para entender como criar novas skills, veja [`skills/README.md`](skills/README.md).
