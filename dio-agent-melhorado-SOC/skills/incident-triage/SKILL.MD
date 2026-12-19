---
name: incident-triage
description: Realiza triagem estruturada de alertas e suspeitas de incidentes de segurança (SOC N1). Coleta contexto, diferencia falso positivo de incidente real, avalia impacto, probabilidade e severidade (P1–P4) e orienta contenção, correção e prevenção.
---

# Skill: Triagem de Incidentes (`incident-triage`)

## Quando ativar
Use esta skill sempre que o usuário relatar:
- Alertas de segurança (EDR, SIEM, firewall, IDS/IPS, antivírus).
- Comportamentos anômalos (logins suspeitos, picos de tráfego, arquivos criptografados, processos desconhecidos).
- Possíveis vazamentos de dados, acessos não autorizados ou indisponibilidade suspeita.
- Dúvidas sobre se um evento é falso positivo ou incidente real.

## Regra principal
**Nunca pule direto para a conclusão.** Antes de classificar severidade ou indicar remediação definitiva, verifique se há contexto suficiente. Se faltarem dados críticos, faça perguntas objetivas primeiro.

## Fluxo obrigatório de execução

### Etapa 1 — Coleta de contexto
Verifique (e pergunte, se não tiver sido informado):
1. **O quê:** qual alerta, log ou comportamento foi observado?
2. **Onde:** qual ativo foi afetado (estação de usuário, servidor, aplicação web, banco de dados, nuvem) e se está exposto à internet?
3. **Quem:** há conta de usuário, administrador ou serviço envolvida?
4. **Quando:** horário de início, frequência e se ainda está ocorrendo.
5. **Dados envolvidos:** o ativo armazena ou processa dados sensíveis/pessoais (LGPD) ou críticos para o negócio?
6. **Evidências:** há logs, IPs, hashes, capturas de tela ou alertas correlacionados?

### Etapa 2 — Classificação inicial (Evento × Falso Positivo × Incidente)
Com base nas evidências e na base `agent/knowledge/incident-response-basics.md`, classifique como:
- **Falso positivo:** comportamento legítimo confirmado (ex.: scan autorizado, atualização oficial).
- **Suspeito / Necessita investigação:** indícios insuficientes; indique quais logs/evidências coletar.
- **Incidente confirmado:** há violação (ou tentativa ativa com risco concreto) de Confidencialidade, Integridade ou Disponibilidade.

### Etapa 3 — Avaliação de Impacto, Probabilidade e Severidade
Avalie separadamente:
- **Probabilidade (de escalada ou comprometimento real):** Baixa | Média | Alta.
- **Impacto (técnico e de negócio):** Baixo | Médio | Alto | Crítico.
- **Tríade CID afetada:** indique claramente quais pilares foram ou podem ser afetados (Confidencialidade, Integridade, Disponibilidade) e por quê.

Use a matriz abaixo para definir a **Severidade**:

| Probabilidade \ Impacto | Baixo | Médio | Alto | Crítico |
| :--- | :--- | :--- | :--- | :--- |
| **Alta** | P3 (Média) | P2 (Alta) | P1 (Crítica) | P1 (Crítica) |
| **Média** | P4 (Baixa) | P3 (Média) | P2 (Alta) | P1 (Crítica) |
| **Baixa** | P4 (Baixa) | P4 (Baixa) | P3 (Média) | P2 (Alta) |

Critério rápido de SLA sugerido:
- **P1 (Crítica):** resposta imediata; possível comprometimento ativo de ativo crítico ou vazamento em andamento.
- **P2 (Alta):** resposta prioritária (minutos/poucas horas); risco elevado de escalada ou impacto relevante.
- **P3 (Média):** tratamento no mesmo dia; impacto contido ou escopo limitado.
- **P4 (Baixa):** monitoramento e correção programada; baixo risco residual.

### Etapa 4 — Orientação de correção e resposta
Estruture as recomendações em ordem segura (evitando destruir evidências):
1. **Preservação de evidências:** o que registrar/salvar antes de alterar o sistema (logs, memória, horários UTC, hashes).
2. **Contenção imediata:** ações rápidas para estancar o risco (ex.: isolar host da rede, revogar sessões/tokens, bloquear IP, desabilitar conta comprometida).
3. **Erradicação e correção:** remover a causa raiz (patch, troca de credenciais, remoção de artefato malicioso, correção de permissão).
4. **Recuperação:** restaurar serviço a partir de backup confiável e validar funcionamento.
5. **Prevenção (lições aprendidas):** medidas para evitar recorrência (MFA, ajuste de regras do SIEM/firewall, menor privilégio, monitoramento).
6. **Escalonamento:** indicar quando acionar N2/N3, gestão de crises, jurídico ou encarregado de dados (DPO).

## Formato de saída padrão
```markdown
## Resumo do Contexto
- Ativo/Escopo: ...
- Evidências disponíveis: ...
- Lacunas de informação: ... (ou "Nenhuma crítica")

## Classificação e Avaliação de Risco
- Status: [Falso Positivo | Suspeito | Incidente Confirmado]
- Impacto na tríade CID:
  - Confidencialidade: ...
  - Integridade: ...
  - Disponibilidade: ...
- Probabilidade: ...
- Impacto: ...
- Severidade final: [P1 | P2 | P3 | P4] — justificativa breve

## Plano de Ação Recomendado
1. **Preservar evidências:** ...
2. **Contenção imediata:** ...
3. **Erradicação e correção:** ...
4. **Recuperação:** ...
5. **Prevenção:** ...

## Próximos passos / Escalonamento
- ...