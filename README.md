# Agente Especializado em Triagem de Incidentes (`incident-triage`)

## 1. Qual especialização foi dada ao agente e por quê
O agente foi especializado em **Triagem de Incidentes de Segurança (nível SOC N1)**.

Escolhi essa especialização porque, em cibersegurança, um erro comum ao lidar com alertas e suspeitas é responder rápido demais — seja descartando um ataque real como falso positivo, seja recomendando ações destrutivas (como reiniciar ou formatar uma máquina) antes de salvar evidências. Com essa especialização, o agente deixa de dar respostas genéricas e passa a seguir um método estruturado: entender o contexto, diferenciar falso positivo de incidente real, avaliar risco e orientar a resposta em ordem segura.

## 2. Arquivos criados e alterados

### Criados
- **`skills/incident-triage/SKILL.md`** — instruções operacionais que o agente segue quando identifica um possível incidente (gatilhos de ativação, perguntas obrigatórias de contexto, matriz Impacto × Probabilidade com severidade `P1–P4`, avaliação da tríade CID, plano de ação e formato fixo de saída).
- **`skills/incident-triage/README.md`** — explicação da skill em linguagem simples para pessoas, com casos de uso, exemplo prático (entrada × saída esperada) e limitações.
- **`agent/knowledge/incident-response-basics.md`** — base de conhecimento com os conceitos fundamentais de **vulnerabilidade, ameaça e risco**, a **tríade CID** (Confidencialidade, Integridade e Disponibilidade), diferença entre evento/alerta/falso positivo/incidente, ciclo de resposta NIST/SANS, IoCs comuns e boas práticas de triagem.

### Alterados
- **`agent/persona.md`** — adicionado o trecho *“Postura em Incidentes de Segurança”*, orientando o agente a adotar papel de analista SOC N1 defensivo, coletar contexto antes de concluir e classificar sempre o risco antes de recomendar correções.
- **`AGENTS.md`** — adicionada a linha da skill `incident-triage` na tabela de skills para que o agente saiba exatamente em quais situações deve ativá-la e onde encontrar suas instruções.

## 3. Como rodar o agente no harness e melhoria escolhida

### Como rodar no Google Antigravity
1. Abra a pasta raiz do repositório no **Google Antigravity** (certifique-se de que `AGENTS.md`, `agent/persona.md`, `agent/knowledge/incident-response-basics.md` e `skills/incident-triage/` estejam salvos).
2. Inicie uma **nova conversa/sessão com o agente** para que o harness carregue a tabela atualizada do `AGENTS.md` e indexe o `SKILL.md` da nova skill.
3. Envie um prompt de teste para validar a ativação da skill `incident-triage`. Exemplo:
   > *"Recebi um alerta no SIEM de 45 tentativas falhas de login SSH seguidas de 1 login bem-sucedido na conta `admin` de um servidor Linux exposto à internet, vindo de um IP desconhecido às 03:12."*
4. Confira se a resposta segue o fluxo esperado:
   - Resume o contexto e aponta lacunas (ou faz perguntas antes de fechar o diagnóstico);
   - Classifica entre falso positivo, suspeito ou incidente confirmado;
   - Avalia impacto na tríade CID, probabilidade, impacto e severidade (`P1–P4`);
   - Orienta as ações em ordem segura: preservar evidências → contenção → erradicação → recuperação → prevenção e escalonamento.

### Melhoria escolhida
A principal melhoria implementada foi a **coleta obrigatória de contexto combinada com classificação estruturada de severidade (matriz Impacto × Probabilidade `P1–P4`) e preservação de evidências antes da correção**.

Em vez de responder direto com uma lista genérica de dicas de segurança, o agente agora:
- Checa informações essenciais do incidente (ativo, exposição, conta, horário e sensibilidade dos dados);
- Separa claramente **fatos observados** de **hipóteses**;
- Justifica a severidade com base na **tríade CID**;
- Evita a perda de provas forenses ao priorizar a preservação de logs e evidências antes de contenção e erradicação.
