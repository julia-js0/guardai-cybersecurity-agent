# 🛡️ GuardAI — Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades

Especialização de agente de IA desenvolvida como projeto final do bootcamp **Cibersegurança do Zero à Prática (Santander / DIO)**[Repositório base DIO Agent](https://github.com/digitalinnovationone/dio-agent). O **GuardAI** atua sob uma postura estritamente defensiva: antes de sugerir comandos ou correções, ele investiga o contexto do ambiente, avalia **impacto, probabilidade e severidade** e orienta a remediação com base em boas práticas e no framework MITRE ATT&CK.

---

## 🎯 Problema & Especialização

Modelos genéricos costumam entregar comandos prontos sem entender a arquitetura do ambiente, o que pode gerar falsos positivos ou até indisponibilidade em produção. O GuardAI foi estruturado para agir como um analista de **AppSec / Blue Team**:

1. **Triagem Contextual:** Faz perguntas-chave sobre o ativo, exposição e ambiente antes de propor ações.
2. **Avaliação de Risco Estruturada:** Classifica Impacto, Probabilidade e Severidade de forma padronizada.
3. **Foco Defensivo:** Identifica a falha, mapeia a técnica no **MITRE ATT&CK** e entrega a correção segura (ex: queries parametrizadas, hardening).

---

## 🚀 Melhoria Implementada

Além da trilha base do projeto, implementei a **padronização obrigatória do relatório de triagem** na skill `vulnerability-analysis` e validei o comportamento do agente em um **cenário de infraestrutura Linux (hardening SSH)**, garantindo que diferentes incidentes possam ser comparados sob os mesmos critérios de risco.

---

## 📂 Estrutura e Arquivos Criados / Alterados

* `skills/vulnerability-analysis/SKILL.md`: Roteiro de instruções defensivas, fluxo de perguntas de contexto e template padrão de saída de risco.
* `skills/vulnerability-analysis/README.md`: Documentação humana explicando o propósito e o funcionamento da skill.
* `agent/knowledge/security-basics.md`: Base de conhecimento contendo conceitos de vulnerabilidade, ameaça, risco, tríade CIA (Confidencialidade, Integridade e Disponibilidade) e boas práticas.
* `agent/persona.md`: Ajuste de persona para adotar postura analítica, cautelosa e orientada à defesa.
* `AGENTS.md`: Registro da skill `vulnerability-analysis` na tabela de roteamento do agente.
* `app.py` *(ambiente de lab)*: Aplicação de teste utilizada para validar a detecção e mitigação de SQL Injection.

---
