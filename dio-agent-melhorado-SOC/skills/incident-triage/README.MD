---

### 2. `skills/incident-triage/README.md`

```markdown
# Skill: Triagem de Incidentes (`incident-triage`)

## Para que serve
Esta skill especializa o agente para atuar como um analista de **SOC N1** na triagem de alertas e suspeitas de incidentes de segurança. Em vez de dar uma resposta genérica ou apressada, o agente:

1. Reúne e valida o contexto do ocorrido;
2. Diferencia falso positivo, evento suspeito e incidente real;
3. Avalia **impacto**, **probabilidade**, **severidade (P1–P4)** e efeitos na **tríade CID**;
4. Orienta a resposta em ordem segura (evidências → contenção → erradicação → recuperação → prevenção).

## Quando usar
- Recebeu um alerta de antivírus, EDR, firewall ou SIEM e quer saber o risco real.
- Notou tentativas repetidas de login, acesso em horário incomum ou pico de tráfego.
- Suspeita de vazamento de dados, phishing executado ou ransomware.
- Precisa priorizar qual incidente tratar primeiro e quais ações tomar.

## Exemplo de uso

**Entrada do usuário:**
> "Meu SIEM gerou um alerta de 45 tentativas falhas de login SSH seguidas de 1 login bem-sucedido na conta `admin` de um servidor Linux exposto à internet, vindo de um IP estrangeiro às 03:12 da manhã."

**Comportamento esperado do agente:**
1. Reconhece indício forte de força bruta bem-sucedida (**Incidente Confirmado / Suspeito de alto risco**).
2. Aponta perguntas de contexto adicionais (esse servidor guarda dados sensíveis? há MFA? o IP pertence a algum administrador em viagem?).
3. Avalia impacto em **Confidencialidade** (acesso administrativo), **Integridade** (alteração de arquivos/logs) e **Disponibilidade** (possível parada do serviço).
4. Classifica como **P1 (Crítica)** ou **P2 (Alta)** dependendo da criticidade do servidor.
5. Orienta ações seguras: salvar logs (`auth.log`), revogar sessão/chave, bloquear IP, investigar persistência, redefinir senha e ativar autenticação por chave + MFA + bloqueio de SSH direto pela internet.

## Limitações
- Não substitui uma equipe completa de Resposta a Incidentes (CSIRT), perícia forense ou assessoria jurídica/LGPD.
- Não executa comandos nem acessa logs automaticamente: depende das informações fornecidas pelo usuário.
- Atua somente com foco defensivo.