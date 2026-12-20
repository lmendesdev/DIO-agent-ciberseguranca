# Skill: Testes de Segurança (`security-testing`)

Essa skill ajuda você a planejar e fazer **testes defensivos em laboratório**, para ter certeza de que uma proteção funciona de verdade e sempre dentro da ética.

## Quando ela é usada

O agente usa essa skill sozinho quando você pede para:
- testar se uma correção (como uma consulta parametrizada) realmente bloqueia entradas indevidas;
- conferir uma regra de login, permissão ou firewall no seu laboratório;
- montar um teste simples e seguro antes de dar um exercício como pronto.

## Como funciona

1. **Confirma que é laboratório seu ou autorizado** (recusa alvos externos sem permissão).
2. **Define o que se espera antes do teste.**
3. **Escolhe o jeito mais leve e seguro** (ler código/configuração, teste negativo inofensivo e novo teste após corrigir).
4. **Analisa o resultado junto com você** (saída esperada, erros e logs).
5. **Manda falhas confirmadas** para a skill [`vulnerability-analysis`](../vulnerability-analysis/README.md).

## Exemplo de prompt

```text
Corrigi o labs/app.py no meu laboratório local para usar consulta parametrizada.
Me ajuda a planejar um teste de segurança seguro para confirmar a correção?
```

## Arquivos desta pasta

- [`SKILL.md`](SKILL.md): o roteiro que o agente segue.
- `README.md`: esta explicação para quem está lendo o projeto.
