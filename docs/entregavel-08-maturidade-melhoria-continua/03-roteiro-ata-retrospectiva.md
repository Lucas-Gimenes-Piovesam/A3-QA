# Entregável 8 — Ata de Retrospectiva do Projeto A3-QA

**Projeto:** Expense Tracker — Gestão e Qualidade de Software  
**Data:** 30/11/2026  
**Horário da reunião:** [INSERIR HORÁRIO REAL]  
**Modalidade sugerida:** Reunião on-line  
**Participantes:** Lucas Gimenes Piovesam e Eduardo Juvenasso  
**Período analisado:** Novembro de 2026  
**Status:** Minuta para validação pelos participantes.

## 1. Objetivo

Avaliar as práticas utilizadas no desenvolvimento do Expense Tracker, identificar os resultados alcançados, analisar dificuldades e propor melhorias no processo de garantia da qualidade de software.

## 2. Resultados observados

O projeto apresenta as seguintes evidências:

- Os dez entregáveis foram documentados no GitHub.
- Os Pull Requests #1 a #6 foram integrados à branch `main`.
- O pipeline de integração contínua executou testes automatizados, verificações de cobertura e análise estática.
- Foram corrigidas falhas relacionadas à aceitação de valores financeiros inválidos, como `NaN`, `Infinity` e orçamentos negativos.
- O experimento de inovação apresentou seis casos conformes na versão inicial e dez na versão corrigida, utilizando o mesmo conjunto de dez testes.

Também foram identificadas limitações no registro de horas, na rastreabilidade do ciclo TDD e na comparação controlada entre testes manuais e apoiados por IA.

## 3. Retrospectiva — START, STOP e CONTINUE

### START — Começar

**Proposta:** Registrar o esforço real das atividades, documentar as decisões das reuniões e manter evidências completas das execuções de testes.

**Justificativa:** Melhorar a precisão das estimativas e a rastreabilidade das atividades.

### STOP — Parar

**Proposta:** Evitar commits sem alterações efetivas e a conclusão de atividades sem evidências suficientes.

**Justificativa:** Reduzir inconsistências entre o histórico de desenvolvimento e a documentação, especialmente nas etapas de TDD.

### CONTINUE — Continuar

**Proposta:** Manter o uso de branches, Pull Requests, revisão por pares e integração contínua.

**Justificativa:** Essas práticas contribuíram para identificar problemas e validar alterações antes da integração ao código principal.

## 4. Plano de ações de melhoria

| Ação proposta | Responsável sugerido | Prazo |
|---|---|---|
| Revisar os resultados do experimento de testes manuais versus IA | Lucas | 30/11/2026 |
| Conferir as evidências do ciclo TDD e registrar suas limitações | Eduardo | 30/11/2026 |
| Revisar métricas, gráficos e relatório acadêmico | Lucas | 30/11/2026 |
| Conferir a demonstração do código e os materiais da apresentação | Lucas e Eduardo | 30/11/2026 |

**Situação das ações:** A confirmar pelos participantes. As atividades que não forem concluídas até a entrega deverão ser identificadas como pendentes.

## 5. Avaliação da maturidade — CMMI

O mini-diagnóstico acadêmico documentado no Entregável 8 avaliou nove dimensões do processo, obtendo **11 de 18 pontos**, equivalentes a 61,1% da rubrica interna adotada.

Os pontos fortes observados foram gestão de configuração, integração contínua e revisão por pares.

As principais oportunidades de melhoria envolveram planejamento, documentação de reuniões, rastreabilidade dos requisitos e evidências do TDD.

Essa avaliação é interna e não representa certificação ou classificação oficial de maturidade CMMI.

## 6. Revisão dos OKRs

**Objetivo 1:** Melhorar a rastreabilidade das alterações e dos testes críticos.

**Objetivo 2:** Aprimorar o planejamento e a documentação das atividades.

**Objetivo 3:** Preservar a estabilidade do pipeline de integração contínua.

Os resultados-chave, as metas e os indicadores estão detalhados no documento `04-roadmap-e-okrs-qualidade.md`.

**Prazo de revisão dos resultados:** 30/11/2026.

## 7. Conclusão

O projeto demonstrou avanços na qualidade do Expense Tracker por meio da implementação de validações financeiras, testes automatizados, integração contínua e controle de versões.

A avaliação também identificou limitações no processo de desenvolvimento e na documentação das atividades, permitindo definir propostas de melhoria.

O principal aprendizado é que a qualidade de software depende não apenas de corrigir defeitos, mas também de estabelecer processos verificáveis, medir resultados e registrar decisões.

## 8. Validação pelos participantes

**Data prevista de validação:** 30/11/2026

**Lucas Gimenes Piovesam:** [CONFIRMAR APROVAÇÃO]

**Eduardo Juvenasso:** [CONFIRMAR APROVAÇÃO]

**Decisões alteradas durante a reunião:** [REGISTRAR, SE HOUVER]

**Forma de validação:** Aprovação da ata ou comentário no Pull Request.

**Status final:** Aguardando confirmação da reunião e aprovação pelos participantes.
