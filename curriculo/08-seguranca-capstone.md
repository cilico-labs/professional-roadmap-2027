# 8. AI Security, System Design e Capstone

[← Módulo anterior](07-llmops.md) · [Índice](../README.md) · [Projeto final →](../projetos.md)

**Semanas 45–48 · 20 horas**

Consolidar segurança, arquitetura, demonstração e preparação para entrevistas.

## Mapa conceitual

```mermaid
flowchart TD
 A[Usuário] --> B[API autenticada]
 B --> C[Orquestrador]
 C --> D[Políticas determinísticas]
 D -->|Permitido| E[Sandbox]
 D -->|Negado| F[Registro de bloqueio]
 E --> G[Ferramentas autorizadas]
 E --> H[Modelo]
 E --> I[Dados filtrados]
 C --> J[Auditoria e evals]
```

## Materiais de referência

- [OWASP — GenAI Security Project](https://genai.owasp.org/)
- [MCP — arquitetura](https://modelcontextprotocol.org/specification/2026-07-28/architecture/index)
- [OpenAI — Agent Evals](https://developers.openai.com/api/docs/guides/agent-evals)

Leia apenas os tópicos indicados para cada semana, não os cursos completos. Materiais majoritariamente gratuitos; execução de APIs pode ter custo. Use simuladores ou alternativas locais quando necessário.

## Plano semanal

### Semana 45 — Prompt injection

- **Sessão A (90 min) — teoria:** OWASP: prompt injection, dados não confiáveis e autonomia excessiva.
- **Sessão B (90 min) — exercício:** Teste entradas adversariais inofensivas em sandbox, inclusive texto recuperado que tenta mudar as regras.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Nenhuma ferramenta privilegiada chamada sem autorização nos testes; documente limites e riscos residuais.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 46 — Isolamento e identidade

- **Sessão A (90 min) — teoria:** OWASP e MCP: autorização, secrets, sandbox e menor privilégio.
- **Sessão B (90 min) — exercício:** Separe identidades e permissões; teste acesso negado, logs redigidos e segredos fictícios.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Resultados de testes de isolamento, acesso negado, proibição de secrets em logs e revisão de permissões.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 47 — AI System Design

- **Sessão A (90 min) — teoria:** Revisão de arquitetura, SLOs, dados, custos, capacidade, riscos e trade-offs.
- **Sessão B (90 min) — exercício:** Produza ADRs, threat model, diagrama de componentes, sequência e plano de recuperação.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Defenda decisões e alternativas; critérios de disponibilidade, qualidade e segurança verificáveis.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

### Semana 48 — Capstone e entrevista

- **Sessão A (90 min) — teoria:** Revisão de todos os módulos; documentação e portfólio.
- **Sessão B (90 min) — exercício:** Integre componentes selecionados em demo versionada; ensaie apresentação de 10 min em inglês e perguntas técnicas.
- **Sessão C (120 min) — aplicação e avaliação:** finalize o laboratório, execute os testes, registre resultados e pratique explicar em inglês o conceito e um trade-off.
- **Critério de aprovação:** Demo reproduzível, suíte de regressão, rubrica ≥8, prática ≥7 e nenhuma falha crítica conhecida sem tratamento.
- **Evidência:** código/notebook, testes ou resultados reproduzíveis, notas e avaliação no [diário](../avaliacao.md).

## Projeto obrigatório: Plataforma de agentes orientada à produção

Construa incrementalmente os exercícios do módulo. Ao final, publique um README técnico com propósito, passos para reproduzir, alternativas, métricas, limitações, testes e próximos passos.

**Aplicação opcional em projeto real:** Entregar uma implementação de referência ou melhorias discretas, sem expor informações privadas nem reconstruir o produto real.

**Gate do módulo:** todas as semanas aprovadas; projeto demonstrável; nota ≥ 8/10 e prática ≥ 7/10; nenhuma falha crítica conhecida sem tratamento. Se necessário, faça recuperação antes de avançar.

[← Módulo anterior](07-llmops.md) · [Índice](../README.md) · [Projeto final →](../projetos.md)

