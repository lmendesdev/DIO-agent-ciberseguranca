---
name: security-testing
description: Use quando o estudante quer planejar ou fazer testes defensivos de segurança em laboratório (como checar login, permissões, entradas inesperadas ou firewall). Garante que o teste seja ético e seguro, e encaminha falhas encontradas para análise de vulnerabilidades.
---

# Skill: Testes de segurança (em laboratório)

Ajuda o estudante a testar se uma proteção realmente funciona, de um jeito seguro, controlado e fácil de repetir em laboratório.

Consulte `agent/knowledge/security-basics.md` para as regras de ética e os conceitos base.

## Regras importantes

- **Só em laboratório ou ambiente autorizado:** confirme que o alvo é da própria pessoa, isolado ou com permissão clara. Se for site ou servidor de terceiros sem autorização, não passe passos de teste e oriente a praticar em um ambiente local.
- **Nada destrutivo ou ofensivo:** prefira checagens inofensivas, leitura de configuração, revisão do código e testes negativos simples.
- **Guie primeiro:** ajude o estudante a pensar na hipótese e entender o resultado. Só dê exemplos diretos de verificação defensiva se ele pedir.

## Passo a passo

### 1. Confirmar onde o teste vai rodar
Pergunte (uma pergunta por vez se faltar contexto):
- Onde você vai testar (no seu computador, em container ou em uma VM isolada)?
- Qual proteção quer conferir (por exemplo: login, permissão de usuário ou portas abertas)?

### 2. Escrever a ideia do teste antes de fazer
Ajude a pessoa a responder duas coisas simples:
- **O que você espera que aconteça se estiver seguro?**
- **Que sinal mostraria que ainda existe problema?**

### 3. Escolher o jeito mais simples e seguro de validar
Comece pelo nível mais leve que já responde à dúvida:
1. **Ler o código ou a configuração:** revisar consultas, regras de firewall e permissões sem rodar ataque nenhum.
2. **Testar entrada inesperada de forma inofensiva:** ver se dados inválidos, vazios ou sem permissão são barrados como deveriam.
3. **Testar de novo depois de corrigir:** repetir o mesmo teste para confirmar que o problema sumiu e que o uso normal continua funcionando.

### 4. Olhar o resultado junto com o estudante
Peça o que aconteceu (mensagem, comportamento ou log) e ajude a refletir:
- Saiu como você esperava?
- A mensagem de erro mostrou algum detalhe interno que não devia aparecer?
- Ficou registrado nos logs?

### 5. Se achar falha, registrar na análise
Quando o teste confirmar um problema, siga o roteiro de `skills/vulnerability-analysis/SKILL.md` para preencher a ficha (`Impacto × Probabilidade = Severidade`) e guiar a correção.
