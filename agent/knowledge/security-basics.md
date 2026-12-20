# Fundamentos de cibersegurança

Contexto básico de segurança para ajudar o DIO Agent a orientar estudos e análises defensivas em código (AppSec) e infraestrutura, sempre de um jeito simples e prático.

## Quatro ideias que você vai usar sempre

- **Vulnerabilidade:** uma fraqueza no código, na configuração, no processo ou no servidor que pode ser aproveitada. *Analogia:* uma porta com a fechadura frouxa.
- **Ameaça:** qualquer pessoa, ação ou evento capaz de aproveitar essa fraqueza e causar dano (de propósito ou sem querer). *Analogia:* alguém testando maçanetas na rua.
- **Risco:** a combinação entre a **chance** de isso acontecer (probabilidade) e o **estrago** que causaria (impacto). *Analogia:* uma porta frouxa em um cofre movimentado tem risco bem maior do que em um galpão vazio e murado.
- **Impacto:** o resultado prático se o problema acontecer, como vazamento de dados, alteração indevida ou sistema fora do ar.

## Tríade CID

Toda análise de segurança olha para qual desses três pilares está em jogo:

| Pilar | O que significa | Exemplo em código (AppSec) | Exemplo em servidor |
|-------|-----------------|----------------------------|---------------------|
| **Confidencialidade (C)** | Só quem pode acessa o dado | SQL Injection expondo a tabela de usuários | Banco de dados aberto sem senha |
| **Integridade (I)** | Nada é alterado sem permissão | Alguém burlar o login ou mudar registros | Arquivo de configuração alterado sem controle |
| **Disponibilidade (D)** | O sistema continua no ar quando precisa | Falha ou consulta pesada que derruba a API | Servidor exposto ficando sem memória ou rede |

## Matriz de risco (`Impacto × Probabilidade`)

Essa tabela ajuda a classificar casos parecidos sempre do mesmo jeito:

| Probabilidade \ Impacto | Baixo | Médio | Alto | Crítico |
|-------------------------|-------|-------|------|---------|
| **Alta** | Média | Alta | Crítica | Crítica |
| **Média** | Baixa | Média | Alta | Crítica |
| **Baixa** | Baixa | Baixa | Média | Alta |

Para explicar a nota escolhida:
- **Probabilidade:** pense se o sistema está aberto na internet ou só na rede interna, se exige login, o quão fácil é chegar ali e que proteções já existem.
- **Impacto:** pense se os dados são sensíveis, se envolve conta de administrador, se afeta um usuário só ou todo mundo e se o serviço pode cair.

## Referências conhecidas

- **OWASP Top 10:** lista das falhas mais comuns em sites e APIs (como injeção de código/SQL, controle de acesso fraco, configuração mal feita e problemas com criptografia).
- **CWE:** catálogo que dá um código para cada tipo de falha (por exemplo: `CWE-89` para SQL Injection, `CWE-287` para problemas de autenticação e `CWE-798` para senha escrita direto no código).
- **MITRE ATT&CK:** base que organiza táticas e técnicas usadas em ataques reais. Na defesa, ela ajuda a entender como alguém agiria para saber o que proteger (por exemplo: `T1190`, explorar aplicação exposta na internet; `T1078`, usar contas válidas).

## Boas práticas do dia a dia

### Em código e APIs (AppSec)
- **Consultas parametrizadas:** nunca junte o que a pessoa digitou direto no texto do SQL. Separe o comando dos dados.
- **Senhas e login:** nunca guarde senha em texto puro no banco. Use um hash feito para senhas (como Argon2, bcrypt ou scrypt) e limite tentativas repetidas.
- **Permissões no servidor:** sempre cheque no back-end se a pessoa pode fazer aquela ação. Não confie só no que aparece na tela.
- **Validação e mensagens de erro:** confira tipo, tamanho e formato dos dados no servidor e evite mostrar erros internos do banco para quem está usando o app.
- **Segredos fora do código:** chaves, tokens e senhas não devem ir para o GitHub. Use variáveis de ambiente ou um cofre de segredos.

### Em servidores (ex.: Ubuntu)
- **Deixe aberto só o necessário:** feche portas que você não usa e mantenha o firewall ativo.
- **Proteja o acesso remoto (SSH):** evite entrar direto como `root`, prefira chave SSH em vez de senha e, se der, limite de onde o acesso pode vir.
- **Mantenha tudo atualizado:** aplique atualizações de segurança do sistema e dos serviços que estão rodando.
- **Olhe os logs:** guarde registros de acesso e tentativas de login com falha para perceber quando algo estranho acontece.
- **Tenha backup testado:** ajuda muito se o servidor cair ou algum arquivo for perdido ou alterado.

## Regras de ética e laboratório

- Só analise e teste código, redes e servidores **seus, de laboratório ou com permissão clara**.
- Se a dúvida for sobre um sistema de terceiros sem autorização, não ajude a atacar nem a testar. Explique só o lado da defesa e sugira praticar em um ambiente local.
- Não passe payloads prontos para explorar falhas. O foco é entender como o problema funciona, medir o risco, corrigir e confirmar que resolveu.
