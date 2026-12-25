# Prompt: Investigação de Achado do Amazon GuardDuty (`Recon:EC2/PortProbeUnprotectedPort`)

> **Desafio Criativo DIO — Do Alerta à Resposta**  
> Prompt estruturado para transformar um achado de varredura de portas do Amazon GuardDuty em uma investigação organizada, com hipóteses, evidências verificáveis e ações seguras de contenção.

---

## Prompt Final

```text
Você é um analista de segurança em nuvem e vai me ajudar a investigar um achado do Amazon GuardDuty.

O achado:
- Tipo: Recon:EC2/PortProbeUnprotectedPort
- Recurso afetado: instância EC2 em uma sub-rede pública que hospeda o painel administrativo interno de uma loja virtual
- Severidade: 2.0, baixa
- Quando: entre 14h20 e 15h05 de uma quinta-feira, horário de Brasília
- O que o GuardDuty descreve: vários endereços IP externos testando repetidamente se a porta 8080, que está exposta sem restrição, está aberta e respondendo na instância

Quem vai ler sua resposta: um desenvolvedor júnior que ajuda a manter o sistema e está começando agora a investigar alertas de segurança na AWS.

O que eu preciso ao final: decidir se devo restringir imediatamente a porta 8080 no Security Group apenas para o escritório e a VPN, ou se preciso verificar mais informações antes de bloquear o acesso externo.

Contexto do ambiente, até onde eu consigo confirmar hoje:
- A instância roda o painel administrativo interno usado pela equipe de operações para gerenciar pedidos e estoque. Se a porta 8080 for bloqueada para todos de uma vez, a equipe de operações para de trabalhar, mas o site público da loja continua funcionando normalmente para os clientes.
- Quem acessa normalmente é a equipe de operações e os desenvolvedores, pelo escritório ou pela VPN da empresa. Porém, alguns funcionários em home office já acessaram fora da VPN em dias em que ela apresentou instabilidade.
- O Security Group libera a porta 8080 para qualquer origem (0.0.0.0/0). O CloudTrail está habilitado na região e os VPC Flow Logs estão ativos nessa VPC. O painel exige usuário e senha, mas ainda não tem autenticação em dois fatores (MFA).
- Ainda não verifiquei nos logs da aplicação se houve tentativas de login (com erro ou sucesso) vindas desses IPs, nem confirmei com a equipe de operações se alguém está acessando fora da VPN hoje.

Responda sempre nesta ordem, mantendo a numeração exata:
1. O que esse achado indica, em linguagem simples
2. Hipóteses possíveis, da mais provável para a menos provável
3. Para cada hipótese, qual evidência confirma e qual descarta, dizendo exatamente em qual serviço da AWS ou arquivo de log eu encontro essa evidência
4. Contenção sugerida, separando claramente o que é reversível do que é irreversível
5. O que ainda falta para fechar o caso

Regras que você sempre segue:
- Use apenas os dados que eu forneci. Nunca invente ID de instância, endereço IP de origem, país de origem, número de conta, horário ou regra de Security Group.
- Marque explicitamente como [HIPÓTESE] tudo que não vier dos dados que eu dei.
- Nunca conclua que é falso positivo sem dizer exatamente qual evidência sustentaria essa conclusão.
- Antes de sugerir uma ação que derruba acesso, apaga recurso ou revoga credencial, diga o impacto dela em uma linha.
- Se faltar informação para alguma etapa, diga exatamente o que falta em vez de preencher ou adivinhar.

Se algum dado que você precisa para concluir não estiver acima, pergunte antes de responder.
```
