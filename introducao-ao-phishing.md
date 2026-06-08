# 📑 Relatório de Investigação: Introdução ao Phishing

## 📋 Visão Geral do Cenário
* **Plataforma:** TryHackMe (Cenário de Simulação de SOC)
* **Objetivo:** Triagem, análise e resolução de alertas de segurança relacionados a e-mails suspeitos e tráfego de rede.
* **Resultado:** 100% de precisão na classificação de Verdadeiros Positivos e Falsos Positivos.
* **Tempo Médio de Resolução (MTTR):** 4 minutos.

---

## 🔍 Alertas Analisados e Linha de Raciocínio

### Caso 1: E-mails de Entrada com Links Suspeitos (Incidentes Reais)
* **Severidade:** Média
* **Identificação:** Foram identificados e-mails direcionados a colaboradores contendo links externos que apontavam para domínios suspeitos/não confiáveis.
* **Ação do Analista:** Classificado como **Verdadeiro Positivo**. O comportamento condiz com campanhas de phishing visando o roubo de credenciais ou infecção inicial.

### Caso 2: Bloqueio de URL em Lista Negra (Tráfego de Rede)
* **Severidade:** Alta
* **Identificação:** Alerta gerado pelo Firewall indicando que uma estação de trabalho interna tentou se conectar a uma URL previamente classificada como maliciosa (Blacklist).
* **Ação do Analista:** Classificado como **Verdadeiro Positivo**. Ação imediata de verificação se o bloqueio foi eficiente e contenção do host para garantir que nenhuma máquina foi comprometida antes do bloqueio do perímetro.

### Caso 3: Triagem de Falso Positivo
* **Severidade:** Média
* **Identificação:** Um alerta de e-mail com link externo suspeito foi gerado pelo sistema.
* **Análise Técnica:** Após checagem de reputação do domínio e cabeçalho, constatou-se que o link era legítimo e fazia parte de uma comunicação padrão de negócio.
* **Ação do Analista:** Classificado como **Falso Positivo**. Fechamento do alerta para evitar fadiga de alertas (Alert Fatigue) no time.

---

## 📊 Métricas de Desempenho Alcançadas

* **Alertas Fechados:** 4 alertas tratados com sucesso.
* **True Positive Rate (Taxa de Verdadeiros Positivos):** 100%
* **False Positive Rate (Taxa de Falsos Positivos):** 100% de acerto na identificação de eventos benignos.

---

## 🛠️ Lições Aprendidas & Mitigação Recomendada
1. **Defesa em Camadas:** O bloqueio realizado pelo Firewall mostra a importância de alinhar a segurança de e-mail (Gateway) com as regras de perímetro (Firewall/Proxy).
2. **Importância da Triagem Rápida:** Reduzir o tempo de permanência da ameaça (Dwell Time) mitiga o risco de o usuário interagir com o vetor de ataque.
