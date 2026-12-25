# 🎯 Desafio Criativo DIO: Do Alerta à Resposta (Amazon GuardDuty)

Este repositório contém o prompt final desenvolvido para o desafio **Do Alerta à Resposta: Prompt para Investigar um Achado do Amazon GuardDuty**, da DIO.

## 📄 Arquivo do Prompt
* [prompt-guardduty.md](./prompt-guardduty.md) — Prompt completo para investigação do achado `Recon:EC2/PortProbeUnprotectedPort` (varredura de portas em instância EC2).

## 🧩 O que o prompt inclui
1. **Descrição do achado e público-alvo:** dados reais do console do GuardDuty (tipo, recurso, severidade `2.0`, janela de tempo e resumo) voltados para um desenvolvedor júnior.
2. **Contexto do ambiente:** impacto de indisponibilidade, padrão de acesso esperado, controles existentes (*Security Group*, *VPC Flow Logs*, *CloudTrail*) e lacunas ainda não verificadas.
3. **Estrutura obrigatória e regras de segurança:** resposta ordenada em 5 etapas, marcação explícita de `[HIPÓTESE]`, proibição de inventar dados e aviso de impacto antes de qualquer ação de contenção.
