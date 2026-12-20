# Skill: Revisão DevSecOps (`devsecops-review`)

Essa skill traz a segurança para o dia a dia de quem programa, ajudando você a revisar mudanças, *diffs* ou *Pull Requests* antes de colocá-los em produção.

## Quando ela é usada

O agente usa essa skill sozinho quando você pede para:
- revisar um PR, commit ou *diff* procurando problemas de segurança;
- saber se uma mudança está segura para ir para produção;
- fazer um checklist rápido de segurança antes do merge.

## Como funciona

1. **Entende o objetivo** e que parte do sistema a mudança afeta.
2. **Passa por um checklist simples** (entradas/consultas, login/permissões, segredos, erros/logs e bibliotecas/portas).
3. **Classifica riscos altos ou críticos** usando a ficha da skill [`vulnerability-analysis`](../vulnerability-analysis/README.md).
4. **Dá um resumo claro** (*Pode seguir*, *Atenção antes do merge* ou *Segura antes de subir*), conduzindo com perguntas primeiro.

## Exemplo de prompt

```text
Antes de fazer merge deste PR, vou colar o diff da função de login.
Faz uma revisão DevSecOps comigo e me diz se tem algum risco de segurança?
```

## Arquivos desta pasta

- [`SKILL.md`](SKILL.md): o roteiro que o agente segue.
- `README.md`: esta explicação para quem está lendo o projeto.
