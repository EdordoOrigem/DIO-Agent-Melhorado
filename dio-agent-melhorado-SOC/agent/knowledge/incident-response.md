# Fundamentos de Segurança e Resposta a Incidentes

Este documento serve como base conceitual para a triagem e classificação de incidentes de segurança.

## 1. Conceitos fundamentais: Vulnerabilidade, Ameaça e Risco

- **Vulnerabilidade:** fraqueza em um sistema, configuração, código ou processo que pode ser explorada.
  - *Exemplo:* servidor SSH exposto à internet com senha fraca e sem MFA.
- **Ameaça:** qualquer agente, ação ou evento com potencial de explorar uma vulnerabilidade e causar dano (intencional ou acidental).
  - *Exemplo:* atacante automatizado realizando ataque de força bruta.
- **Risco:** probabilidade de uma ameaça explorar uma vulnerabilidade combinada ao impacto que isso causaria ao negócio.
  - *Fórmula conceitual:* `Risco = Probabilidade × Impacto`.
  - *Exemplo:* alta chance de invasão via senha fraca em um servidor com dados de clientes gera risco crítico.

## 2. Tríade CID (CIA Triad)

Todo incidente deve ser avaliado conforme o pilar afetado:

- **Confidencialidade:** garantir que informações sejam acessadas apenas por quem tem autorização.
  - *Violação típica:* vazamento de banco de dados, roubo de credenciais, leitura indevida de arquivos.
- **Integridade:** garantir que dados e sistemas sejam exatos, completos e não alterados sem autorização.
  - *Violação típica:* alteração de logs, adulteração de registros financeiros, injeção de código malicioso.
- **Disponibilidade:** garantir que sistemas e dados estejam acessíveis quando necessário para quem tem permissão.
  - *Violação típica:* ataque DDoS, ransomware criptografando servidores, exclusão de arquivos críticos.

## 3. Evento, Alerta, Falso Positivo e Incidente

- **Evento:** qualquer ocorrência observável em um sistema ou rede (ex.: um usuário realizou login).
- **Alerta:** evento que acionou uma regra de monitoramento por parecer anômalo.
- **Falso positivo:** alerta disparado por atividade legítima e autorizada (ex.: teste interno agendado).
- **Incidente de segurança:** evento (ou série de eventos) que compromete ou ameaça seriamente a confidencialidade, integridade ou disponibilidade de ativos ou dados.

## 4. Ciclo de Resposta a Incidentes (referência NIST / SANS)

1. **Preparação:** políticas, backups testados, monitoramento e contatos de escalonamento definidos antes do incidente.
2. **Detecção e Análise (Triagem):** validar o alerta, coletar evidências, definir escopo e atribuir severidade (P1–P4).
3. **Contenção:** impedir que o dano aumente (curto prazo: isolar máquina/revogar sessão; longo prazo: regras temporárias e monitoramento reforçado).
4. **Erradicação:** eliminar a causa raiz (malware, conta indevida, vulnerabilidade explorada).
5. **Recuperação:** restaurar sistemas a partir de backups confiáveis e monitorar de perto antes de normalizar.
6. **Lições Aprendidas:** documentar linha do tempo, causa raiz e melhorias para evitar repetição.

## 5. Indicadores de Comprometimento (IoCs) comuns
- Endereços IP ou domínios desconhecidos/maliciosos.
- Hashes de arquivos suspeitos.
- Contas criadas ou elevadas para administrador sem solicitação aprovada.
- Execução de comandos incomuns, alterações de registro ou tarefas agendadas suspeitas.
- Comunicação de saída repetitiva (beaconing) ou picos de transferência de dados (exfiltração).

## 6. Boas práticas durante a triagem
- **Preservar antes de corrigir:** colete logs, horários (preferencialmente em UTC), IPs e evidências antes de reiniciar ou formatar ativos.
- **Princípio do menor privilégio:** contas comprometidas devem ter acesso revogado ou reduzido ao mínimo imediatamente.
- **Comunicação clara e objetiva:** diferencie fatos observados (comprovados em log) de hipóteses.
- **Não confiar no ativo comprometido:** para validação e recuperação, use mídia/backup limpo e confiável.
- **Defesa em profundidade:** após corrigir a falha imediata, recomende controles complementares (MFA, segmentação de rede, atualização de patches, alertas aprimorados).