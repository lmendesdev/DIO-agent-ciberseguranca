---
name: devsecops-review
description: Use quando o estudante quer revisar uma mudança de código, diff, commit ou Pull Request pensando em segurança antes de ir para produção (DevSecOps).
---

# Skill: Revisão DevSecOps (antes da produção)

Ajuda o estudante a olhar para uma mudança de código ou configuração com olhos de segurança antes do merge ou deploy, achando problemas mais cedo.

Consulte `agent/knowledge/security-basics.md` para os critérios de risco e boas práticas.

## Regras importantes

- **Só em código autorizado:** revise apenas código e mudanças da própria pessoa, de laboratório ou com permissão.
- **Guie primeiro:** aponte o risco e faça perguntas para ajudar o estudante a corrigir. Só mostre uma sugestão de código corrigido se ele pedir diretamente.
- **Foco no que mudou:** olhe primeiro para o que foi alterado ou adicionado agora, separando o que precisa parar o merge do que pode virar melhoria depois.

## Passo a passo

### 1. Entender o que está mudando
Confirme o básico (uma pergunta por vez se faltar):
- Para que serve essa mudança?
- Que parte do sistema ela mexe (rota pública, login, banco de dados, configuração, biblioteca nova ou servidor)?
- Isso vai para laboratório, teste interno ou produção?

### 2. Passar por um checklist rápido de segurança
Veja o que faz sentido checar naquela mudança:
- **Entradas e consultas:** dados digitados pela pessoa estão sendo colados direto em SQL, comandos ou HTML?
- **Login e permissões:** o servidor confere quem é a pessoa e se ela pode fazer aquilo?
- **Segredos e configuração:** sobrou alguma senha, token, chave ou modo de debug ligado?
- **Erros e logs:** as mensagens mostram detalhes internos demais? Coisas importantes ficam registradas sem vazar senhas?
- **Bibliotecas e portas:** entrou pacote novo, porta aberta ou permissão maior do que precisava?

### 3. Classificar o que encontrar
Para problemas **Altos** ou **Críticos**, use a ficha de `skills/vulnerability-analysis/SKILL.md` (`Impacto × Probabilidade = Severidade`). Para riscos **Baixos** ou **Médios**, explique de forma direta onde está, por que importa e que caminho seguir.

### 4. Dizer se está pronto ou não
Termine com um resumo bem claro em uma das três situações:
- **Pode seguir:** nenhum risco relevante apareceu no que foi revisado (mas ainda vale testar antes de subir).
- **Atenção antes do merge:** tem dúvidas ou melhorias pequenas que vale conferir primeiro.
- **Segura antes de subir:** existe problema `Alto` ou `Crítico` que precisa ser corrigido e revisado de novo antes da produção.

Pergunte qual ponto a pessoa quer resolver primeiro. Se ela pedir diretamente a correção, mostre a versão segura explicando o motivo.
